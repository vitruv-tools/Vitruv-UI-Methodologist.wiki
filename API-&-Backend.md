# API & Backend

This page documents the REST API exposed by the `methodologistUI-backend`, how the frontend authenticates, and how the WebSocket-based LSP connections work.

The full interactive API reference is available via Swagger UI at:
```
http://localhost:9811/swagger-ui.html
```

---

## Base URL

All REST endpoints are prefixed with `/api/v1`. The base URL is configured per environment via `REACT_APP_API_BASE_URL`.

| Environment | Base URL |
|---|---|
| Local | `http://localhost:9811` |
| Staging | BW-Cloud instance (see `.env.staging`) |

---

## Authentication

All endpoints except sign-up, login, forgot-password, and token refresh require a valid JWT in the `Authorization` header:

```
Authorization: Bearer <accessToken>
```

Tokens are issued by the backend after validating credentials against Keycloak. The frontend stores them in `localStorage` under `auth.access_token` and `auth.refresh_token`.

### Auth flow

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant BE as Backend
    participant KC as Keycloak

    User->>FE: Enter credentials
    FE->>BE: POST /api/v1/users/login
    BE->>KC: Validate
    KC-->>BE: OK
    BE-->>FE: { accessToken, refreshToken }

    Note over FE,BE: Token expiry
    FE->>BE: POST /api/v1/users/access-token/by-refresh-token
    BE-->>FE: New tokens
```

---

## Endpoints

### Authentication & Users

| Method | Endpoint | Description | Auth required |
|---|---|---|---|
| `POST` | `/api/v1/users/login` | Sign in with username + password, returns token pair | No |
| `POST` | `/api/v1/users/sign-up` | Register a new account | No |
| `POST` | `/api/v1/users/access-token/by-refresh-token` | Exchange refresh token for a new access token | No |
| `POST` | `/api/v1/users/forgot-password` | Send password reset email | No |
| `POST` | `/api/v1/users/verify-otp` | Verify email with OTP code | Yes (unverified) |
| `POST` | `/api/v1/users/resend-otp` | Request a new OTP code | Yes (unverified) |
| `GET` | `/api/v1/users` | Get current user info (from JWT) | Yes |
| `PUT` | `/api/v1/users/{id}` | Update first name and last name | Yes |
| `PUT` | `/api/v1/users/change-password` | Change password (requires current password) | Yes |
| `GET` | `/api/v1/users/search` | Search users by name/email (for member invite) | Yes |

---

### VSUMs (Projects)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/vsums/find-all` | List all VSUMs the user has access to (paginated) |
| `GET` | `/api/v1/vsums/find-all-removed` | List soft-deleted VSUMs (paginated) |
| `POST` | `/api/v1/vsums` | Create a new VSUM |
| `GET` | `/api/v1/vsums/{id}` | Get a single VSUM |
| `GET` | `/api/v1/vsums/{id}/details` | Get VSUM with metamodels and relations (canvas load) |
| `PUT` | `/api/v1/vsums/{id}` | Rename a VSUM |
| `PUT` | `/api/v1/vsums/{id}/sync-changes` | Save canvas state (metamodels + reaction edges) |
| `POST` | `/api/v1/vsums/{id}/builds` | Start an asynchronous build |
| `GET` | `/api/v1/vsums/{id}/builds` | List the builds of a VSUM |
| `GET` | `/api/v1/vsums/{id}/builds/{buildId}` | Get the state and result of a build |
| `GET` | `/api/v1/vsums/{id}/builds/{buildId}/artifact` | Download the built JAR as `.zip` |
| `GET` | `/api/v1/vsums/{id}/builds/{buildId}/bundle` | Download the easy deploy package as `.zip` |
| `DELETE` | `/api/v1/vsums/{id}` | Soft-delete a VSUM |
| `PUT` | `/api/v1/vsums/{id}/recovery` | Recover a soft-deleted VSUM |

#### VSUM versions

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/vsum-histories/find-all/vsumId={vsumId}` | List available saved versions of a VSUM |
| `PUT` | `/api/v1/vsums/{versionId}/recovery` | Restore a specific VSUM version |

#### VSUM members

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/vsum-users/vsumId={vsumId}` | List all members of a VSUM |
| `POST` | `/api/v1/vsum-users/add-member` | Add a user as a member of a VSUM |
| `DELETE` | `/api/v1/vsum-users/{id}/remove-member` | Remove a member from a VSUM |

---

### Metamodels

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/meta-models` | Create a metamodel record (after uploading files) |
| `GET` | `/api/v1/meta-models` | List all metamodels accessible to the user |
| `GET` | `/api/v1/meta-models/find-all` | Search/filter metamodels by domain, keyword, etc. |
| `GET` | `/api/v1/meta-models/{id}` | Get a single metamodel |
| `PUT` | `/api/v1/meta-models/{id}` | Update metamodel metadata |
| `DELETE` | `/api/v1/meta-models/{id}` | Delete a metamodel |

---

### Files

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/files` | Upload a file (`ECORE`, `GEN_MODEL`, or `REACTION` type) |
| `GET` | `/api/v1/files/{id}` | Download/read a file by ID |
| `PUT` | `/api/v1/files/{id}` | Update an existing file (e.g. save reaction code) |
| `DELETE` | `/api/v1/files/{id}` | Delete a file |

Files are uploaded separately and then referenced by ID when creating or updating a metamodel or reaction.

---

### Save canvas state

The save action on the canvas calls `PUT /api/v1/vsums/{id}/sync-changes` with the following payload:

```json
{
  "metaModelIds": [1, 2, 3],
  "metaModelRelationRequests": [
    {
      "sourceId": 1,
      "targetId": 2,
      "reactionFileId": 42
    }
  ]
}
```

`metaModelIds` is the list of metamodels currently on the canvas. `metaModelRelationRequests` describes each reaction edge — source metamodel, target metamodel, and the ID of the `.reactions` file (0 if not yet initialized).

---

## LSP WebSocket endpoints

The backend exposes two WebSocket endpoints, one per LSP:

| LSP | WebSocket path | JAR |
|---|---|---|
| Reactions DSL | `/lsp/reactions` | `tools.vitruv.dsls.reactions.ide.jar` |
| NeoJoin | `/lsp/neojoin` | `tools.vitruv.neojoin.frontend.ide.jar` |

Each connection spawns a dedicated Xtext LSP process for that session. The frontend communicates with it using JSON-RPC over the WebSocket, proxied transparently by the backend.

```mermaid
sequenceDiagram
    participant ME as Monaco Editor
    participant BE as Backend WS endpoint
    participant LSP as Xtext Process

    ME->>BE: WS connect /lsp/reactions
    BE->>LSP: Spawn process, write .ecore files to temp workspace
    loop JSON-RPC
        ME->>LSP: initialize, didOpen, didChange, completion/…
        LSP-->>ME: diagnostics, completions, hover
    end
    ME->>BE: WS disconnect
    BE->>LSP: Terminate process
```

---

## Error response format

All error responses from the backend follow this structure:

```json
{
  "message": "Human-readable error description",
  "error": "SHORT_ERROR_CODE"
}
```

The frontend extracts the `message` field for display. If neither field is present, the raw response text is shown as a fallback.

---

## Keycloak SSO (KIT Login)

The KIT SSO flow does not go through the standard login endpoint. Instead:

1. Frontend redirects user to `/auth` (Keycloak authorization URL)
2. Keycloak authenticates and redirects back to `/auth/callback` with an authorization code
3. Frontend sends the code to the backend, which exchanges it for a token pair
4. Backend returns `{ accessToken, refreshToken }` — same format as password login

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant KC as Keycloak
    participant BE as Backend

    User->>FE: Click "KIT Login"
    FE->>KC: Redirect to /auth (authorization URL)
    KC->>User: KIT login form
    User->>KC: Credentials
    KC->>FE: Redirect to /auth/callback?code=...
    FE->>BE: POST exchange authorization code
    BE->>KC: Validate code
    KC-->>BE: Token
    BE-->>FE: { accessToken, refreshToken }
```