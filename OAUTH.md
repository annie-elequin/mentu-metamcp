# OAuth for the MetaMCP gateway (connecting Claude)

Claude's custom connectors (claude.ai, Desktop, mobile) sign in with OAuth. They can't send a fixed `Authorization: Bearer ...` header, so the bearer-token gateway can't be added as a connector as-is.

`@mentu/metamcp@1.0.0`, which this stack already installs, has a built-in **OAuth resource-server mode**. When it's on, the gateway:

- validates JWT access tokens against your authorization server's JWKS (RS*, ES* and PS256 are accepted)
- checks that `iss` matches `METAMCP_AUTH_ISSUER` exactly and that `aud` matches `METAMCP_RESOURCE_URL` exactly
- serves RFC 9728 Protected Resource Metadata at `/.well-known/oauth-protected-resource/mcp`, without auth
- answers unauthenticated requests with `401` and a `WWW-Authenticate: Bearer resource_metadata="..."` challenge, which is what starts Claude's sign-in

No code changes to the gateway are needed. You need an OAuth server that issues JWT access tokens with your MCP URL as the audience. This guide uses [Logto](https://docs.logto.io/) (open source, self-hosted), because its API resources put the requested resource (RFC 8707, which Claude sends) into `aud`.

> **Heads-up:** OAuth mode and bearer mode don't combine. Once OAuth is on, anything that sends the bearer token **to the gateway** stops working. The config UI keeps using the bearer token.

> **Before you start:** if Claude's **Add custom connector** dialog shows a **Request headers** section (a beta for some accounts), you can paste the bearer token there and skip all of this.

## 1. Pick your URLs

Examples below use placeholders. Swap in your own domain.

| What | Example | Notes |
| - | - | - |
| MCP gateway | `https://mcp.example.com/mcp` | Must be public HTTPS. This exact string is the resource URL. |
| Logto (sign-in) | `https://auth.example.com` | Must be public HTTPS. Claude's servers call its discovery and token endpoints. |
| Logto admin console | `http://nas.local:3002` | Keep it on your LAN only. |

Anthropic's requests come from `160.79.104.0/21`, so a WAF or geo-block in front of either host can break sign-in.

## 2. Run Logto

Logto needs Postgres. A minimal stack, adapted from Logto's Docker docs (check [their current compose file](https://docs.logto.io/logto-oss/get-started-with-oss) before deploying):

```yaml
services:
  logto-postgres:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: logto
      POSTGRES_PASSWORD: ${LOGTO_DB_PASSWORD}
    volumes:
      - logto-db:/var/lib/postgresql/data

  logto:
    image: svhd/logto:latest
    restart: unless-stopped
    depends_on:
      - logto-postgres
    entrypoint: ["sh", "-c", "npm run cli db seed -- --swe && npm start"]
    ports:
      - "3001:3001"   # sign-in / OIDC (proxy this publicly)
      - "3002:3002"   # admin console (LAN only)
    environment:
      TRUST_PROXY_HEADER: 1
      DB_URL: postgres://logto:${LOGTO_DB_PASSWORD}@logto-postgres:5432/logto
      ENDPOINT: https://auth.example.com
      ADMIN_ENDPOINT: http://nas.local:3002

volumes:
  logto-db:
```

In Nginx Proxy Manager, add proxy hosts with SSL:

- `auth.example.com` → Logto port `3001`
- `mcp.example.com` → MetaMCP port `8080` (proxy the whole host, so `/.well-known/...` reaches the gateway too)

## 3. Configure Logto

In the admin console:

1. **Lock down sign-up:** under *Sign-in experience*, turn off self-registration, then create your own user under *User management*.
2. **API resource:** *API resources* → *Create*. Set the **API identifier** to your exact MCP URL, for example `https://mcp.example.com/mcp`. Under *Permissions*, add `mcp:access`.
3. **Role:** *Roles* → create a user role (for example `mcp-user`), give it the `mcp:access` permission, and assign it to your user. Only users with this role get a token the gateway accepts.
4. **App for Claude:** *Applications* → *Create* → **Traditional web**. Add the redirect URI `https://claude.ai/api/mcp/auth_callback`. Note the **App ID** and **App secret**.

Your issuer is `https://auth.example.com/oidc` and your JWKS URL is `https://auth.example.com/oidc/jwks`. You can confirm both at `https://auth.example.com/oidc/.well-known/openid-configuration`.

## 4. Turn on OAuth mode in this stack

In the Portainer stack's environment variables, keep `METAMCP_HTTP_BEARER_TOKEN` (the UI uses it) and add:

```
METAMCP_RESOURCE_URL=https://mcp.example.com/mcp
METAMCP_AUTH_ISSUER=https://auth.example.com/oidc
METAMCP_AUTH_JWKS_URI=https://auth.example.com/oidc/jwks
METAMCP_AUTH_REQUIRED_SCOPES=mcp:access
METAMCP_AUTH_SUPPORTED_SCOPES=mcp:access
```

Redeploy the stack. No image rebuild is needed, because only environment variables changed.

Check it:

- Logs should show `gateway authorization` with `mode: oauth`. A half-set config (only one of the two required values) stops the container on purpose.
- `https://mcp.example.com/.well-known/oauth-protected-resource/mcp` should return JSON naming your issuer.
- `curl -i -X POST https://mcp.example.com/mcp` with no token should return `401` with a `WWW-Authenticate` header.

## 5. Add the connector in Claude

1. Settings → Connectors (or Plugins) → **Add custom connector**.
2. URL: `https://mcp.example.com/mcp`, exactly the same string as `METAMCP_RESOURCE_URL`.
3. Under **Advanced settings**, enter the Logto **App ID** as the OAuth Client ID and the **App secret** as the Client Secret.
4. Click **Connect**, sign in to Logto, and approve.

## Troubleshooting

- **"Couldn't reach the MCP server" and Logto sees no traffic:** Claude couldn't find the metadata. Check step 4's metadata URL through your public hostname.
- **Sign-in works, then every call is 401:** the token's `aud` or `iss` doesn't match. `aud` must equal `METAMCP_RESOURCE_URL` byte for byte (watch for a trailing slash), and `iss` must equal `METAMCP_AUTH_ISSUER`. Decode a token at jwt.io to compare.
- **`insufficient_scope`:** your user doesn't have the role with `mcp:access`.
- **Other clients (Cursor, Claude Desktop config files):** they can sign in with OAuth through `npx mcp-remote https://mcp.example.com/mcp`. Add a Logto **Native** app with a `http://localhost` redirect for those.
- **Going back to bearer mode:** clear `METAMCP_RESOURCE_URL` and `METAMCP_AUTH_ISSUER` and redeploy.
