# Design: MCP on Edge & Agent Authentication (AAuth)

**Status**: Proposal
**Authors**: Design Research
**Date**: 2026-03-09
**Tracking**: agentgateway enhancement proposal

---

## Executive Summary

This document proposes two major capability expansions for agentgateway:

1. **MCP on Edge** — Enable agentgateway to run at the network edge with caching, stateless session handling, and edge-local MCP servers, dramatically reducing latency for agent-to-tool communication.

2. **AAuth (Agent Authentication)** — Introduce a first-class agent identity and authentication framework that goes beyond user-centric JWT validation to support agent credentials, delegation chains, token exchange, and trust degradation.

These two capabilities are synergistic: edge deployment requires lightweight, self-contained auth decisions; agent auth requires a gateway that can enforce trust policies close to the caller.

---

## Part 1: MCP on Edge

### 1.1 Problem Statement

Today, every MCP request flows through the gateway to upstream MCP servers:

```
Agent → agentgateway → MCP Server (origin)
```

For globally distributed agents, this means:
- **High latency**: Tool discovery (`tools/list`) takes a full round-trip even though tool catalogs rarely change
- **Redundant initialization**: Stateless mode sends `initialize` + `initialized` on every request
- **No response caching**: Identical tool calls from different agents always hit upstream
- **Single-region sessions**: In-memory `SessionManager` doesn't support multi-region deployment

### 1.2 Current Architecture Analysis

**Relevant code paths:**

| Component | File | Role |
|-----------|------|------|
| `StreamableHttpService` | `mcp/streamablehttp.rs` | Handles POST/GET/DELETE for streamable HTTP |
| `SessionManager` | `mcp/session.rs:414-526` | In-memory HashMap of sessions |
| `Relay.send_fanout` | `mcp/handler.rs` | Fans out to all upstreams, merges responses |
| `McpHttpClient` | `mcp/upstream/client.rs` | HTTP client with session affinity pinning |
| Session encoding | `http/sessionpersistence.rs` | Encrypted session state (already supports cookies) |
| Stateless mode | `mcp/session.rs:54-86` | `stateless_send_and_initialize()` wraps each request |

**Key observations:**
- Session state can already be encoded/decoded for resumption (`get_or_resume_session`, line 435)
- The `Encoder` in `sessionpersistence` supports encrypted state transfer — this is the foundation for edge session portability
- Stateless mode already handles per-request initialization — suitable for edge nodes that don't maintain connections
- `merge_tools()`, `merge_prompts()`, `merge_resources()` produce deterministic results for the same upstream configuration

### 1.3 Proposed Changes

#### 1.3.1 Tool Catalog Caching

**Goal**: Cache `ListTools`, `ListPrompts`, `ListResources`, and `ListResourceTemplates` responses at the gateway layer.

**Design**:

```rust
// New struct in mcp/cache.rs
pub struct McpCatalogCache {
    tools: RwLock<Option<CachedResponse<ListToolsResult>>>,
    prompts: RwLock<Option<CachedResponse<ListPromptsResult>>>,
    resources: RwLock<Option<CachedResponse<ListResourcesResult>>>,
    resource_templates: RwLock<Option<CachedResponse<ListResourceTemplatesResult>>>,
    ttl: Duration,
}

struct CachedResponse<T> {
    data: T,
    cached_at: Instant,
    etag: Option<String>,
}

impl McpCatalogCache {
    /// Returns cached result if valid, or None to trigger upstream fetch
    pub fn get_tools(&self) -> Option<ListToolsResult> { ... }

    /// Stores result from upstream, returns the merged + RBAC-filtered version
    pub fn put_tools(&self, result: ListToolsResult) { ... }

    /// Invalidate on upstream notification or config change
    pub fn invalidate_all(&self) { ... }
}
```

**Integration point** — `Relay.send_fanout()` in `handler.rs`:

```rust
// Before fanning out to upstreams:
ClientRequest::ListToolsRequest(_) => {
    if let Some(cached) = self.catalog_cache.get_tools() {
        // Apply per-request RBAC filtering on cached data
        let filtered = apply_rbac_filter(cached, &cel);
        return Ok(filtered.into_response());
    }
    // Cache miss: proceed with upstream fanout
    let result = self.send_fanout(r, ctx, self.merge_tools(cel)).await;
    if let Ok(ref resp) = result {
        self.catalog_cache.put_tools(extract_tools(resp));
    }
    result
}
```

**Cache invalidation strategies**:
1. **TTL-based** (default): Configurable per-backend, e.g., `cache_ttl: 60s`
2. **Notification-based**: MCP servers can send `notifications/tools/list_changed` — the gateway already handles notifications via `send_notification()`. Wire this to `cache.invalidate_all()`.
3. **Config-change**: When XDS pushes a new configuration, invalidate all caches.

**Configuration**:
```yaml
backends:
  - name: my-mcp-server
    mcp:
      targets:
        - name: tools
          mcp:
            backend:
              host: tools.internal:8080
      cache:
        enabled: true
        ttl: 60s
        # Whether to serve stale while revalidating
        stale_while_revalidate: true
```

**RBAC interaction**: Cached catalog responses must still be filtered per-request based on the caller's identity. The cache stores the **unfiltered** upstream response; RBAC filtering happens at read time using the existing `McpAuthorizationSet.validate()` path. This is safe because RBAC rules are evaluated against the request context (JWT claims, CEL expressions), not against the cached data.

#### 1.3.2 Stateless Edge Sessions

**Goal**: Enable agentgateway instances at the edge to handle MCP requests without shared session state.

**Current foundation**: The `stateless_send_and_initialize()` method already wraps every request with an `InitializeRequest` + `InitializedNotification`. This means each request is self-contained.

**Proposed enhancement — portable session tokens**:

The gateway already has `SessionState::encode()` and `SessionState::decode()` in `sessionpersistence.rs`. Extend this to support a "portable session" mode:

```rust
pub enum SessionMode {
    /// In-memory sessions (current behavior)
    InMemory,
    /// Session state encoded in response headers/cookies
    /// Edge nodes can decode and resume without shared state
    Portable {
        encoder: Encoder,
        /// Max age before requiring re-initialization
        max_age: Duration,
    },
    /// Fully stateless — initialize on every request
    Stateless,
}
```

**How it works**:
1. Edge node receives MCP request with `mcp-session-id` header
2. If `SessionMode::Portable`, decode the session ID to recover `MCPSessionState` (upstream session IDs, pinned backends)
3. Resume the session locally without consulting a central store
4. On response, re-encode updated state into the session ID

This is already partially implemented — `get_or_resume_session()` at `session.rs:435` does exactly this decode+resume flow. The gap is:
- Session IDs today are UUIDs, not encoded state (the encoding only happens after `InitializeRequest`)
- Need to ensure the encoder uses a shared secret across edge nodes (e.g., from config or KMS)

**Configuration**:
```yaml
listeners:
  - name: edge-mcp
    routes:
      - backends:
          - mcp:
              session:
                mode: portable
                encryption_key: file:/secrets/session-key
                max_age: 3600s
```

#### 1.3.3 Edge-Local MCP Servers (WASM)

**Goal**: Run lightweight MCP tools at the edge without upstream round-trips.

**Rationale**: Some MCP tools are stateless transformations (prompt templates, formatters, validators) that don't need backend access. Running them at the edge eliminates latency entirely.

**Design**: Extend `McpTargetSpec` with a WASM variant:

```rust
pub enum McpTargetSpec {
    Sse(SseTargetSpec),
    Mcp(StreamableHTTPTargetSpec),
    Stdio(StdioTargetSpec),
    OpenAPI(OpenAPITarget),
    // NEW: Edge-local WASM module
    Wasm(WasmTargetSpec),
}

pub struct WasmTargetSpec {
    /// Path to the WASM module
    pub module: String,
    /// Memory limit for the WASM instance
    pub max_memory_mb: u32,
    /// Execution timeout per tool call
    pub timeout: Duration,
}
```

**Runtime**: Use `wasmtime` (already well-supported in Rust) with a minimal MCP host interface:

```rust
// WASM guest interface (wit-bindgen)
interface mcp-tool {
    record tool-call {
        name: string,
        arguments: string, // JSON
    }
    record tool-result {
        content: list<content-item>,
        is-error: bool,
    }
    // Called by the gateway to execute a tool
    call-tool: func(call: tool-call) -> tool-result;
    // Called at startup to discover tools
    list-tools: func() -> list<tool-definition>;
}
```

**Use cases**:
- Prompt template rendering (Handlebars/Jinja at the edge)
- Input validation before forwarding to upstream tools
- Response transformation/filtering
- Rate limiting counters (WASM with shared memory)

#### 1.3.4 Edge Deployment Architecture

```
                    ┌─────────────────┐
                    │  Control Plane   │
                    │  (XDS Server)    │
                    └────────┬────────┘
                             │ XDS push
              ┌──────────────┼──────────────┐
              │              │              │
     ┌────────▼───────┐ ┌───▼──────────┐ ┌▼──────────────┐
     │ Edge Gateway   │ │ Edge Gateway  │ │ Edge Gateway   │
     │ (us-east)      │ │ (eu-west)     │ │ (ap-southeast) │
     │                │ │               │ │                │
     │ ┌────────────┐ │ │ ┌───────────┐ │ │ ┌────────────┐ │
     │ │Tool Cache  │ │ │ │Tool Cache │ │ │ │Tool Cache  │ │
     │ │WASM Tools  │ │ │ │WASM Tools │ │ │ │WASM Tools  │ │
     │ │JWT Verify  │ │ │ │JWT Verify │ │ │ │JWT Verify  │ │
     │ │RBAC Engine │ │ │ │RBAC Engine│ │ │ │RBAC Engine │ │
     │ └────────────┘ │ │ └───────────┘ │ │ └────────────┘ │
     └───────┬────────┘ └──────┬────────┘ └───────┬────────┘
             │                 │                   │
             └─────────────────┼───────────────────┘
                               │
                    ┌──────────▼──────────┐
                    │  Origin MCP Servers  │
                    │  (tool backends)     │
                    └─────────────────────┘
```

**What runs at the edge**:
- JWT validation (JWKS already cached by `jwt::Jwt`)
- RBAC/CEL policy evaluation (no network calls needed)
- Tool catalog serving (from cache)
- WASM-based edge tools
- Session encoding/decoding

**What requires origin**:
- Actual tool execution (unless WASM)
- Session creation for stateful backends
- Cache miss resolution

---

## Part 2: Agent Authentication (AAuth)

### 2.1 Problem Statement

The current auth model is **human-user-centric**:

```
Human User → gets JWT from IdP → Agent uses JWT → Gateway validates JWT
```

This breaks down in agentic architectures:
1. **Agent-spawned agents**: Agent A creates Agent B. What identity does B have?
2. **Credential scope**: An agent with a user's JWT has full user permissions. There's no scope reduction.
3. **Trust degradation**: A 3-hop delegation chain (`User → Agent A → Agent B → Tool`) should have less trust than a direct call.
4. **Agent identity**: Agents have no identity of their own — they're invisible in the auth chain.
5. **Audit gap**: You can't distinguish "user called tool X" from "user's agent called tool X on behalf of another agent."

### 2.2 Current Auth Architecture

**Inbound (client → gateway)**:
| Mechanism | File | Scope |
|-----------|------|-------|
| JWT/JWKS | `http/jwt.rs` | Route-level or MCP-backend-level |
| MCP OAuth | `mcp/auth.rs` | MCP-specific, with Auth0/Keycloak support |
| Basic Auth | `http/basicauth.rs` | Route-level |
| API Key | Configured via `BackendAuth::Key` | Per-backend |
| External AuthZ | `http/ext_authz.rs` | Delegated to external service |

**Outbound (gateway → backend)**:
| Mechanism | File | Scope |
|-----------|------|-------|
| Passthrough | `http/auth.rs:154-163` | Forwards validated JWT to backend |
| Static Key | `http/auth.rs:164-170` | Injects static bearer token |
| GCP Token | `http/auth.rs:171-174` | Fetches GCP access/ID token |
| AWS SigV4 | `http/auth.rs:176-178` | Signs request with AWS credentials |
| Azure Token | `http/auth.rs:179-185` | Fetches Azure bearer token |

**RBAC**:
- CEL-based rules in `McpAuthorizationSet` (`mcp/rbac.rs`)
- `Identity` struct wraps JWT `Claims` (`mcp/rbac.rs:103-105`)
- CEL context includes `request.*` and `resource.*` fields
- Missing: `agent.*` fields, delegation context, trust levels

### 2.3 Proposed Agent Identity Model

#### 2.3.1 Agent Identity Token

Introduce a structured agent identity that can be carried in JWTs or a custom header:

```rust
// New: crates/agentgateway/src/auth/agent_identity.rs

/// Represents the identity of an AI agent making a request
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct AgentIdentity {
    /// Unique identifier for this agent instance
    pub agent_id: String,

    /// Type/class of agent (e.g., "coding-assistant", "data-analyst")
    pub agent_type: String,

    /// The agent framework/runtime (e.g., "langchain", "autogen", "claude-code")
    pub agent_runtime: Option<String>,

    /// Trust level (0-100). Decreases with delegation depth.
    pub trust_level: u8,

    /// The delegation chain showing how this agent was authorized
    pub delegation_chain: Vec<DelegationHop>,

    /// Scopes this agent is authorized for
    pub scopes: Vec<String>,

    /// When this identity expires
    pub exp: u64,
}

/// A single hop in the delegation chain
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct DelegationHop {
    /// Who delegated (user sub or agent_id)
    pub delegator: String,

    /// Type of delegator
    pub delegator_type: DelegatorType,

    /// When delegation occurred
    pub delegated_at: u64,

    /// What scopes were granted at this hop
    pub scopes_granted: Vec<String>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum DelegatorType {
    User,
    Agent,
    Service,
}
```

**JWT representation** — Agent identity embedded as custom claims:

```json
{
  "sub": "agent:coding-assistant-abc123",
  "iss": "https://gateway.example.com",
  "aud": ["https://tools.example.com"],
  "exp": 1741564800,
  "agent": {
    "agent_id": "coding-assistant-abc123",
    "agent_type": "coding-assistant",
    "agent_runtime": "claude-code",
    "trust_level": 80,
    "delegation_chain": [
      {
        "delegator": "user:jane@example.com",
        "delegator_type": "User",
        "delegated_at": 1741561200,
        "scopes_granted": ["tools:read", "tools:execute"]
      }
    ],
    "scopes": ["tools:read", "tools:execute"]
  }
}
```

#### 2.3.2 CEL Context Extension

Extend the existing CEL execution context to include agent identity:

```rust
// Extend crates/agentgateway/src/cel/mod.rs

impl ContextBuilder {
    pub fn with_agent_identity(&mut self, identity: &AgentIdentity) -> &mut Self {
        // Makes these available in CEL expressions:
        // agent.id, agent.type, agent.runtime
        // agent.trust_level
        // agent.delegation_chain[0].delegator
        // agent.scopes
        self.set("agent", identity.materialize());
        self
    }
}
```

**Example CEL policies**:

```yaml
# Only allow agents with trust_level >= 50 to execute tools
authorization:
  rules:
    - name: high-trust-agents-only
      match: "agent.trust_level >= 50"
      action: ALLOW

# Block agents more than 2 hops deep from accessing sensitive tools
authorization:
  rules:
    - name: limit-delegation-depth
      match: "size(agent.delegation_chain) <= 2"
      action: ALLOW

# Only coding assistants can call code-execution tools
authorization:
  rules:
    - name: coding-tools-for-coding-agents
      match: >
        resource.tool.id.startsWith('code_') &&
        agent.type == 'coding-assistant'
      action: ALLOW

# Require specific scope for tool execution
authorization:
  rules:
    - name: scope-check
      match: "'tools:execute' in agent.scopes"
      action: ALLOW
```

#### 2.3.3 Trust Degradation

When the gateway processes a request from Agent A that will invoke a tool on behalf of Agent B, it should automatically reduce trust:

```rust
pub struct TrustPolicy {
    /// Trust reduction per delegation hop (default: 20)
    pub degradation_per_hop: u8,
    /// Minimum trust level to allow any request (default: 10)
    pub minimum_trust: u8,
    /// Maximum delegation chain depth (default: 5)
    pub max_depth: usize,
}

impl TrustPolicy {
    pub fn compute_trust(&self, parent_trust: u8, depth: usize) -> Result<u8, AuthError> {
        if depth >= self.max_depth {
            return Err(AuthError::DelegationTooDeep);
        }
        let new_trust = parent_trust.saturating_sub(self.degradation_per_hop * depth as u8);
        if new_trust < self.minimum_trust {
            return Err(AuthError::InsufficientTrust);
        }
        Ok(new_trust)
    }
}
```

**Configuration**:
```yaml
policies:
  - name: trust-policy
    trust:
      degradation_per_hop: 20
      minimum_trust: 10
      max_depth: 5
```

### 2.4 OAuth 2.0 Token Exchange (RFC 8693)

#### 2.4.1 Why Token Exchange

The gateway sits at the intersection of agents and tools. It's the natural place to:
- Accept an agent's token (scoped to the agent's identity)
- Exchange it for a backend-specific token (scoped to the tool being called)
- Enforce scope reduction (an agent can't escalate its own permissions)

Currently, `BackendAuth` only supports static credentials or passthrough. Token exchange adds dynamic, per-request credential generation.

#### 2.4.2 Design

```rust
// New variant in http/auth.rs
pub enum BackendAuth {
    Passthrough {},
    Key(SecretString),
    Gcp(GcpAuth),
    Aws(AwsAuth),
    Azure(AzureAuth),
    // NEW
    TokenExchange(TokenExchangeConfig),
}

pub struct TokenExchangeConfig {
    /// The STS endpoint to call for token exchange
    /// If "local", the gateway acts as its own STS
    pub sts_endpoint: StsEndpoint,
    /// Audience to request for the new token
    pub target_audience: String,
    /// Scopes to request
    pub target_scopes: Vec<String>,
    /// Whether to include the delegation chain in the exchanged token
    pub include_delegation_chain: bool,
}

pub enum StsEndpoint {
    /// Gateway acts as STS — signs tokens itself
    Local {
        /// Signing key for minted tokens
        signing_key: SecretString,
        /// Token TTL
        ttl: Duration,
    },
    /// Delegate to external STS
    Remote {
        url: Url,
    },
}
```

**Flow**:

```
Agent A (trust=80) ──[JWT: agent A token]──► agentgateway
                                                │
                                                ├─ Validate agent A's JWT
                                                ├─ Check RBAC (CEL: agent.trust_level >= 50)
                                                ├─ Token Exchange:
                                                │   subject_token = agent A's JWT
                                                │   target_audience = "tool-server-x"
                                                │   scope = "tools:execute"
                                                │   → Mint new JWT with:
                                                │     - sub: "agent:A"
                                                │     - aud: "tool-server-x"
                                                │     - trust_level: 60 (degraded)
                                                │     - delegation_chain: [user→A]
                                                │     - scope: "tools:execute"
                                                │
                                                └──[JWT: scoped token]──► Tool Server X
```

**RFC 8693 compliance**: The exchange request follows the standard:

```http
POST /oauth/token HTTP/1.1
Content-Type: application/x-www-form-urlencoded

grant_type=urn:ietf:params:oauth:grant-type:token-exchange
&subject_token=<agent-A-jwt>
&subject_token_type=urn:ietf:params:oauth:token-type:jwt
&audience=tool-server-x
&scope=tools:execute
```

#### 2.4.3 Local STS Implementation

For the `StsEndpoint::Local` case, the gateway mints tokens itself:

```rust
// New: crates/agentgateway/src/auth/sts.rs

pub struct LocalSts {
    signing_key: jsonwebtoken::EncodingKey,
    issuer: String,
    default_ttl: Duration,
}

impl LocalSts {
    pub fn exchange(
        &self,
        subject: &AgentIdentity,
        target_audience: &str,
        requested_scopes: &[String],
        trust_policy: &TrustPolicy,
    ) -> Result<String, AuthError> {
        // 1. Validate the subject still has sufficient trust
        let new_depth = subject.delegation_chain.len();
        let new_trust = trust_policy.compute_trust(subject.trust_level, new_depth)?;

        // 2. Scope intersection — can't escalate beyond what subject has
        let granted_scopes: Vec<String> = requested_scopes
            .iter()
            .filter(|s| subject.scopes.contains(s))
            .cloned()
            .collect();

        // 3. Build new identity with extended delegation chain
        let mut new_chain = subject.delegation_chain.clone();
        new_chain.push(DelegationHop {
            delegator: subject.agent_id.clone(),
            delegator_type: DelegatorType::Agent,
            delegated_at: now_secs(),
            scopes_granted: granted_scopes.clone(),
        });

        // 4. Mint JWT
        let claims = AgentJwtClaims {
            sub: subject.agent_id.clone(),
            iss: self.issuer.clone(),
            aud: vec![target_audience.to_string()],
            exp: now_secs() + self.default_ttl.as_secs(),
            agent: AgentIdentity {
                trust_level: new_trust,
                delegation_chain: new_chain,
                scopes: granted_scopes,
                ..subject.clone()
            },
        };

        Ok(jsonwebtoken::encode(&header, &claims, &self.signing_key)?)
    }
}
```

### 2.5 MCP OAuth Integration

The MCP spec defines OAuth-based auth with `.well-known/oauth-protected-resource` discovery. The gateway already implements this in `mcp/auth.rs`. Extend it to support agent-aware flows:

#### 2.5.1 Agent Registration Endpoint

```rust
// Extend mcp/auth.rs with agent-specific registration

pub(super) async fn agent_registration(
    req: &mut Request,
    auth: &McpAuthentication,
    client: PolicyClient,
) -> Result<Response, ProxyError> {
    // Parse agent registration request
    let reg: AgentRegistrationRequest = from_body_with_limit(req.body_mut(), limit).await?;

    // Validate the parent credential (user or agent JWT)
    let parent_identity = extract_identity(req)?;

    // Create agent identity with trust degradation
    let agent_identity = AgentIdentity {
        agent_id: generate_agent_id(),
        agent_type: reg.agent_type,
        agent_runtime: reg.agent_runtime,
        trust_level: compute_trust(parent_identity.trust_level),
        delegation_chain: extend_chain(parent_identity),
        scopes: intersect_scopes(parent_identity.scopes, reg.requested_scopes),
        exp: compute_expiry(reg.requested_ttl),
    };

    // Mint agent credential
    let token = sts.mint_agent_token(&agent_identity)?;

    Ok(json_response(AgentRegistrationResponse {
        agent_id: agent_identity.agent_id,
        access_token: token,
        token_type: "Bearer",
        expires_in: agent_identity.exp - now_secs(),
    }))
}
```

#### 2.5.2 Enhanced Resource Metadata

Extend `ResourceMetadata.to_rfc_json()` to advertise agent auth capabilities:

```json
{
  "resource": "https://gateway.example.com/mcp",
  "authorization_servers": ["https://gateway.example.com"],
  "bearer_methods_supported": ["header"],
  "agent_auth_supported": true,
  "agent_registration_endpoint": "https://gateway.example.com/mcp/agent-registration",
  "token_exchange_endpoint": "https://gateway.example.com/oauth/token",
  "delegation_max_depth": 5,
  "trust_degradation_policy": "linear"
}
```

### 2.6 Mutual Agent Authentication (mTLS)

For high-security environments, agents should prove identity via client certificates:

```rust
// Extend TLS config in types/agent.rs
pub struct AgentMtlsConfig {
    /// CA certificate(s) to validate agent client certs
    pub trusted_cas: Vec<String>,
    /// Extract agent identity from certificate fields
    pub identity_extraction: CertIdentityExtraction,
}

pub enum CertIdentityExtraction {
    /// Extract agent_id from Subject CN
    SubjectCN,
    /// Extract from a SAN URI (e.g., spiffe://trust-domain/agent/agent-id)
    SpiffeUri,
    /// Extract from a custom OID
    CustomOid(String),
}
```

**SPIFFE integration**: Use SPIFFE IDs as agent identifiers:
```
spiffe://example.com/agent/coding-assistant/instance-abc123
```

This integrates with the existing TLS infrastructure (`ServerTLSConfig`) and the `hbone` crate's tunneling protocol.

---

## Part 3: Combined Edge + AAuth Architecture

### 3.1 Edge Auth Decision Flow

```
Agent Request ──► Edge Gateway
                    │
                    ├─ 1. Extract agent identity (JWT or mTLS)
                    ├─ 2. Validate locally (JWKS cached, no network)
                    ├─ 3. Evaluate CEL RBAC (agent.trust_level, agent.scopes)
                    │     ↓ DENY → 403 (never hits origin)
                    │     ↓ ALLOW
                    ├─ 4. Check tool catalog cache
                    │     ↓ HIT → return cached (with per-request RBAC filter)
                    │     ↓ MISS
                    ├─ 5. Token exchange (mint scoped token for origin)
                    └─ 6. Forward to origin with scoped token
```

**Key property**: Steps 1-4 require **zero network calls**. Most read operations (tool discovery, prompt listing) are served entirely at the edge.

### 3.2 Configuration Example

Complete edge + AAuth configuration:

```yaml
binds:
  - name: edge-bind
    protocol: HTTPS
    address: 0.0.0.0
    port: 443
    tls:
      cert: /certs/server.crt
      key: /certs/server.key
      # Agent mTLS
      client_ca: /certs/agent-ca.crt
      client_auth: optional  # allow both mTLS and JWT

listeners:
  - name: mcp-edge
    hostname: "*.edge.example.com"
    routes:
      - match:
          path: /mcp
        backends:
          - mcp:
              targets:
                - name: tools
                  mcp:
                    backend:
                      host: origin-tools.internal:8080
                # Edge-local WASM tools
                - name: prompt-templates
                  wasm:
                    module: /wasm/prompt-templates.wasm
                    timeout: 5s
              cache:
                enabled: true
                ttl: 300s
                stale_while_revalidate: true
              session:
                mode: portable
                encryption_key: file:/secrets/session-key

policies:
  - name: agent-auth
    phase: request
    target:
      route: mcp-edge
    # MCP OAuth with agent extensions
    mcp_authentication:
      issuer: https://auth.example.com
      audiences: ["https://edge.example.com"]
      mode: strict
      jwks:
        url: https://auth.example.com/.well-known/jwks.json

  - name: agent-rbac
    phase: request
    target:
      route: mcp-edge
    authorization:
      rules:
        # Require agent identity
        - name: require-agent
          match: "has(agent.agent_id)"
          action: ALLOW
        # Trust level gate
        - name: minimum-trust
          match: "agent.trust_level >= 20"
          action: ALLOW
        # Scope check for tool execution
        - name: tool-scope
          match: >
            resource.tool.id != '' implies
            'tools:execute' in agent.scopes
          action: ALLOW

  - name: backend-token-exchange
    phase: request
    target:
      backend: tools
    backend_auth:
      token_exchange:
        sts: local
        signing_key: file:/secrets/sts-signing-key
        target_audience: origin-tools
        target_scopes: ["tools:execute", "tools:read"]
        include_delegation_chain: true

  - name: trust-degradation
    phase: request
    target:
      route: mcp-edge
    trust:
      degradation_per_hop: 20
      minimum_trust: 10
      max_depth: 5
```

---

## Part 4: Implementation Plan

### Phase 1: Foundation (Agent Identity + CEL) — ~2-3 weeks

1. Define `AgentIdentity` struct and serialization
2. Add agent identity extraction from JWT custom claims
3. Extend CEL context with `agent.*` fields
4. Add `agent.*` to telemetry/logging
5. Tests: CEL expressions with agent context

**Files to modify**:
- `crates/agentgateway/src/mcp/rbac.rs` — extend `Identity` with `AgentIdentity`
- `crates/agentgateway/src/cel/mod.rs` — add agent context builder
- `crates/agentgateway/src/cel/types.rs` — implement `DynamicType` for `AgentIdentity`
- `crates/agentgateway/src/http/jwt.rs` — extract `agent` claim from JWT
- `crates/agentgateway/src/telemetry/log.rs` — log agent identity fields
- New file: `crates/agentgateway/src/auth/agent_identity.rs`

### Phase 2: Tool Catalog Caching — ~1-2 weeks

1. Implement `McpCatalogCache` with TTL
2. Wire into `Relay.send_fanout()` for list operations
3. Implement notification-based invalidation
4. Add cache metrics (hit/miss/stale)
5. Configuration schema

**Files to modify**:
- New file: `crates/agentgateway/src/mcp/cache.rs`
- `crates/agentgateway/src/mcp/handler.rs` — cache integration
- `crates/agentgateway/src/mcp/mod.rs` — export cache module
- `crates/agentgateway/src/types/agent.rs` — cache config types
- `crates/agentgateway/src/types/local.rs` — local config parsing
- `crates/agentgateway/src/telemetry/metrics.rs` — cache metrics

### Phase 3: Token Exchange — ~2-3 weeks

1. Implement RFC 8693 token exchange endpoint
2. Implement local STS (gateway-as-issuer)
3. Add `TokenExchange` variant to `BackendAuth`
4. Wire token exchange into `apply_backend_auth()`
5. Trust degradation logic
6. Integration with MCP OAuth discovery

**Files to modify**:
- New file: `crates/agentgateway/src/auth/sts.rs`
- New file: `crates/agentgateway/src/auth/token_exchange.rs`
- `crates/agentgateway/src/http/auth.rs` — add `TokenExchange` variant
- `crates/agentgateway/src/mcp/auth.rs` — agent registration endpoint
- `crates/agentgateway/src/types/agent.rs` — config types

### Phase 4: Portable Sessions — ~1-2 weeks

1. Extend `SessionMode` enum
2. Implement portable session encoding in response headers
3. Test cross-instance session resumption
4. Shared encryption key configuration

**Files to modify**:
- `crates/agentgateway/src/http/sessionpersistence.rs` — portable mode
- `crates/agentgateway/src/mcp/session.rs` — session mode dispatch
- `crates/agentgateway/src/mcp/streamablehttp.rs` — session ID handling

### Phase 5: WASM Edge Tools — ~2-3 weeks

1. Add `wasmtime` dependency
2. Define WASM guest interface (WIT)
3. Implement `WasmTargetSpec` and upstream handler
4. Sandbox configuration (memory, timeout, capabilities)
5. Integration with tool catalog cache

**Files to modify**:
- New crate: `crates/agentgateway-wasm/`
- `crates/agentgateway/src/mcp/upstream/mod.rs` — add WASM variant
- New file: `crates/agentgateway/src/mcp/upstream/wasm.rs`
- `crates/agentgateway/Cargo.toml` — wasmtime dependency

### Phase 6: Agent mTLS — ~1 week

1. Extend TLS config for client cert validation
2. Implement certificate-to-identity extraction
3. SPIFFE URI support
4. Test with self-signed agent certs

**Files to modify**:
- `crates/agentgateway/src/store/binds.rs` — client cert config
- `crates/agentgateway/src/types/agent.rs` — `AgentMtlsConfig`
- `crates/agentgateway/src/mcp/auth.rs` — cert identity extraction

---

## Part 5: Industry Landscape & Standards Alignment

### 5.1 Competing IETF Drafts for Agent Auth

As of March 2026, there are **5+ competing IETF Internet-Drafts** addressing AI agent authorization. Our design should be aware of and compatible with these:

| Draft | Focus | Relevance to agentgateway |
|-------|-------|--------------------------|
| **`draft-rosenberg-oauth-aauth-01`** (AAuth) | OAuth 2.1 extension for agents that collect PII via voice/text and exchange for scoped tokens. Includes hallucination protection. | Direct inspiration for our token exchange design. The "AAuth" name comes from this draft. |
| **`draft-oauth-ai-agents-on-behalf-of-user-02`** | Introduces `requested_actor` and `actor_token` for delegated agent access with explicit user consent and auditable delegation chains. | Aligns with our delegation chain model. Consider adopting `actor_token` parameter in token exchange. |
| **`draft-klrc-aiagent-auth-00`** | Agents pause and request step-up authorization (via CIBA) before sensitive actions. | Relevant for high-trust tool calls. Gateway could intercept and trigger step-up auth. |
| **`draft-song-oauth-ai-agent-authorization-00`** | Authorization on target resources for AI agents. | Complements our RBAC model. |
| **`draft-jia-oauth-scope-aggregation-00`** | Scope aggregation for multi-step workflows. Addresses gap that MCP doesn't advertise per-tool scopes. | Critical gap — our design should support per-tool scope declaration in MCP backends. |

**Recommendation**: Don't pick a single draft winner. Design the agent identity model to be **transport-agnostic** — support JWT custom claims, `actor_token` parameters, and SPIFFE SVIDs as interchangeable identity sources. The CEL policy engine already gives us this flexibility.

### 5.2 SPIFFE as Agent Workload Identity

SPIFFE (Secure Production Identity Framework for Everyone) is emerging as the **de facto standard for agent workload identity** in Kubernetes environments:

- **HashiCorp Vault 1.21 Enterprise** added native SPIFFE authentication
- **Red Hat's Kagenti** project deploys SPIFFE-identified AI agents on Kubernetes with automatic SVID rotation
- **NIST** is explicitly evaluating SPIFFE/SPIRE for agent identity
- **Solo.io's Agent Gateway** (our closest open-source competitor) already integrates SPIFFE

The 2026 mantra: **"An Agent should never possess a credential at rest."** SPIFFE SVIDs (X.509 certificates) are short-lived and automatically rotated, solving this.

**Impact on our design**: Phase 6 (Agent mTLS) should be elevated to Phase 2 or 3 priority, with SPIFFE URI extraction as the default identity model for Kubernetes deployments. The `AgentIdentity.agent_id` field should support `spiffe://trust-domain/agent/<agent-type>/<instance-id>` URIs natively.

### 5.3 MCP Auth Spec Evolution

The MCP authorization spec has evolved significantly:

- MCP servers are now **OAuth Resource Servers** implementing **RFC 9728** (Protected Resource Metadata) — agentgateway already implements this in `mcp/auth.rs`
- **Client ID Metadata Documents** (`draft-ietf-oauth-client-id-metadata-document-00`) replacing Dynamic Client Registration — our Keycloak client_registration proxy may need updating
- **Client credentials grant was removed** from the core spec and is being reintroduced via extension — this impacts server-to-server (agent-to-agent) auth
- **Resource Indicators** (June 2025 update) prevent token scope-creep — our token exchange design already handles this via `target_audience`

### 5.4 Competitive Landscape

| Gateway | Auth Differentiator | Edge Support | vs. agentgateway |
|---------|-------------------|--------------|------------------|
| **Kong AI Gateway** | Full MCP spec OAuth 2.1 (v3.12), OIDC, mTLS | Kong global infra | Enterprise leader; we're more agent-native |
| **Solo.io Agent Gateway** | A2A + MCP, SPIFFE integration | Kubernetes-native | Closest competitor; we need SPIFFE parity |
| **Cloudflare Workers** | Built-in OAuth 2.1, Durable Objects for stateful MCP | Global edge network | Leader in edge MCP; our WASM story competes |
| **Fastly Compute** | Wasm-based MCP servers, near-zero cold starts | Global PoPs | Performance-focused edge; validates our WASM approach |
| **TrueFoundry** | Federated SSO (Okta, Azure AD), OAuth 2.0 | Multi-region failover | Enterprise IAM focus; Gartner-recognized |
| **Docker MCP Gateway** | Docker Compose-based policy | Local/self-hosted | Developer experience; different market |

**Key takeaways for agentgateway**:
1. **SPIFFE support is table stakes** — Solo.io already has it, NIST recommends it
2. **Edge MCP is Cloudflare's game to lose** — but their approach is platform-locked. Our advantage is being platform-agnostic (deploy anywhere)
3. **Per-tool scope declaration** is a gap in the MCP spec that gateways can fill — `draft-jia-oauth-scope-aggregation` validates our RBAC approach
4. **MCP + A2A are complementary** — we already support both. The trust/auth gap between them is exactly where our AAuth proposal fits.

### 5.5 Cloudflare's "Code Mode" Innovation

Cloudflare introduced "Code Mode" for MCP which reduces tool token overhead by 99.9% — instead of defining hundreds of tools, a single `search()` + `execute()` pattern covers entire APIs in ~1,000 tokens. This is relevant for our edge story:

- **Implication**: At the edge, tool catalogs should be compressible. Our catalog caching should support both full tool lists and a "code mode" summary format.
- **Opportunity**: agentgateway could offer a similar optimization — a `tools/search` meta-tool that dynamically returns relevant tool subsets based on the agent's query, reducing context window consumption for LLMs.

---

## Part 6: Open Questions

1. **Which IETF draft to prioritize?** `draft-rosenberg-oauth-aauth-01` (AAuth) is the most complete, but `draft-oauth-ai-agents-on-behalf-of-user-02` has better delegation semantics. **Recommendation**: Support both via the extensible CEL/JWT model.

2. **SPIFFE priority**: Should SPIFFE support be Phase 2 (given competitive pressure from Solo.io) or Phase 6 (original plan)? **Recommendation**: Elevate to Phase 2-3.

3. **Delegation chain size**: JWT tokens with deep delegation chains get large. Should we use a reference token pattern (opaque token + introspection endpoint) for chains > N hops?

4. **WASM tooling ecosystem**: Cloudflare uses their own Workers SDK. Fastly uses standard WASM. Should we adopt the Component Model (WASI P2) for maximum portability?

5. **Cache consistency**: With multiple edge nodes, cache invalidation notifications may arrive at different times. Is eventual consistency acceptable for tool catalogs? Cloudflare uses Durable Objects for consistency — we could use the XDS push mechanism.

6. **Trust level semantics**: Is a linear degradation model (subtract N per hop) sufficient, or do we need configurable trust functions (exponential, step-function, custom CEL)?

7. **Backward compatibility**: How do we handle agents that don't support the agent identity token? Fall back to user JWT with `trust_level=100`?

8. **Code Mode equivalent**: Should agentgateway implement a tool search/filter meta-tool to reduce LLM context overhead, similar to Cloudflare's Code Mode?

9. **Per-tool scope advertisement**: The MCP spec doesn't include per-tool scope metadata. Should we extend tool definitions with required scopes (aligning with `draft-jia-oauth-scope-aggregation`)?

---

## References

### Standards & Specifications
- [RFC 8693 — OAuth 2.0 Token Exchange](https://datatracker.ietf.org/doc/html/rfc8693)
- [RFC 9068 — JWT Profile for OAuth 2.0 Access Tokens](https://datatracker.ietf.org/doc/html/rfc9068)
- [RFC 9728 — OAuth Protected Resource Metadata](https://datatracker.ietf.org/doc/html/rfc9728)
- [MCP Specification — Authorization (Draft)](https://modelcontextprotocol.io/specification/draft/basic/authorization)
- [MCP Specification — 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25)
- [OAuth 2.1 Draft (draft-ietf-oauth-v2-1-15)](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)

### IETF Agent Auth Drafts
- [draft-rosenberg-oauth-aauth-01 (AAuth)](https://datatracker.ietf.org/doc/draft-rosenberg-oauth-aauth/)
- [draft-oauth-ai-agents-on-behalf-of-user-02](https://datatracker.ietf.org/doc/draft-oauth-ai-agents-on-behalf-of-user/)
- [draft-jia-oauth-scope-aggregation-00](https://datatracker.ietf.org/doc/draft-jia-oauth-scope-aggregation/)
- [draft-ietf-oauth-client-id-metadata-document-00](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/)

### Industry & Research
- [SPIFFE — Secure Production Identity Framework](https://spiffe.io/)
- [NIST AI Agent Standards Initiative](https://www.nist.gov/caisi/ai-agent-standards-initiative)
- [NIST Concept Paper — Agent Identity & Authorization (PDF)](https://www.nccoe.nist.gov/sites/default/files/2026-02/accelerating-the-adoption-of-software-and-ai-agent-identity-and-authorization-concept-paper.pdf)
- [OpenID Foundation — Identity Management for Agentic AI (PDF)](https://openid.net/wp-content/uploads/2025/10/Identity-Management-for-Agentic-AI.pdf)
- [HashiCorp — SPIFFE for Agentic AI](https://www.hashicorp.com/en/blog/spiffe-securing-the-identity-of-agentic-ai-and-non-human-actors)
- [Solo.io — Can SPIFFE Work for Agent IAM?](https://www.solo.io/blog/agent-identity-and-access-management---can-spiffe-work)
- [Red Hat — Zero Trust AI Agents with Kagenti](https://next.redhat.com/2026/03/05/zero-trust-ai-agents-on-kubernetes-what-i-learned-deploying-multi-agent-systems-on-kagenti/)

### Competitive Intelligence
- [Cloudflare — Remote MCP Servers](https://blog.cloudflare.com/remote-model-context-protocol-servers-mcp/)
- [Cloudflare — Code Mode MCP](https://blog.cloudflare.com/code-mode-mcp/)
- [Fastly — AI Agents on Compute](https://www.fastly.com/blog/ai-agents-fastly-compute-how-it-works-what-makes-it-secure)
- [Kong Enterprise MCP Gateway](https://konghq.com/blog/product-releases/enterprise-mcp-gateway)
- [Auth0 — MCP Spec Updates](https://auth0.com/blog/mcp-specs-update-all-about-auth/)

### agentgateway Issues
- [agentgateway issue #404 — MCP resource multiplexing](https://github.com/agentgateway/agentgateway/issues/404)
