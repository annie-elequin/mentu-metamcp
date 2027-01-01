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

## 2. Run Logto (bundled in this stack)

`docker-compose.yml` already includes Logto and its own Postgres database. The database sits on a private network, so it's off the shared `mcp` network. In the Portainer stack's environment variables, add:

```
LOGTO_DB_PASSWORD=<openssl rand -hex 32>
LOGTO_ENDPOINT=https://auth.example.com
LOGTO_ADMIN_ENDPOINT=http://nas.local:3002
```

The stack refuses to deploy until all three are set. Optional: `LOGTO_PORT` and `LOGTO_ADMIN_PORT` (host ports, defaults `3001` and `3002`) and `LOGTO_TAG` (image tag, default `latest`). The first start seeds the database, which takes a minute.

In Nginx Proxy Manager, add proxy hosts with SSL:

- `auth.example.com` → your NAS on Logto's sign-in port (`3001`)
- `mcp.example.com` → your NAS on MetaMCP's port (`8080`). Proxy the whole host, so `/.well-known/...` reaches the gateway too.

Don't proxy the admin console (`3002`) publicly.

The gateway fetches Logto's signing keys from the public `https://auth.example.com/oidc/jwks` URL (it only accepts HTTPS JWKS URLs), so the NAS has to be able to reach its own public hostname. UniFi gateways normally handle that.

## 3. Configure Logto

In the admin console:

1. **Lock down sign-up:** under *Sign-in experience*, turn off self-registration, then create your own user under *User management*.
   Admin console logins are separate from these users, even with the same username. Logto generates a random password for a new user and shows it once, so use **Reset password** on the user if you missed it.
2. **API resource:** *API resources* → *Create*. Set the **API identifier** to your exact MCP URL, for example `https://mcp.example.com/mcp`: https, no trailing slash.
3. **App for Claude:** *Applications* → *Create* → **Traditional web**. Add `https://claude.ai/api/mcp/auth_callback` under **Redirect URIs** (not the post sign-out field) and click **Save changes**. Note the **App ID** and the app's default **App secret**.

Logto doesn't offer dynamic client registration, so every client needs an app's ID and secret. One app can serve several clients: the Traditional web app above covers claude.ai, Claude Desktop and the Claude mobile apps, and one **Native** app with `http://localhost` and `http://127.0.0.1` redirects can serve every local tool (Cursor, Claude Code, VS Code, `mcp-remote`).

> **About scopes:** Claude's tokens from Logto carry no scopes, so don't require one (see step 4). Access is limited instead by the audience check (only tokens Logto issued for this exact MCP URL) and by sign-up being off (only users you created can sign in). If you later add other people to Logto, for example for single sign-on to other apps, they'll be able to use the gateway too.

Your issuer is `https://auth.example.com/oidc` and your JWKS URL is `https://auth.example.com/oidc/jwks`. You can confirm both at `https://auth.example.com/oidc/.well-known/openid-configuration`.

## 4. Turn on OAuth mode in this stack

In the Portainer stack's environment variables, keep `METAMCP_HTTP_BEARER_TOKEN` (the UI uses it) and add:

```
METAMCP_RESOURCE_URL=https://mcp.example.com/mcp
METAMCP_AUTH_ISSUER=https://auth.example.com/oidc
METAMCP_AUTH_JWKS_URI=https://auth.example.com/oidc/jwks
```

Leave `METAMCP_AUTH_REQUIRED_SCOPES` and `METAMCP_AUTH_SUPPORTED_SCOPES` empty. If you require a scope, Claude signs in fine and then every call fails with `403 insufficient_scope`, because its token has none.

Redeploy the stack. No image rebuild is needed for MetaMCP, because only environment variables changed.

Check it:

- Logs should show `gateway authorization` with `mode: oauth`. A half-set config (only one of the two required values) stops the container on purpose.
- `https://mcp.example.com/.well-known/oauth-protected-resource/mcp` should return JSON naming your issuer.
- `curl -i -X POST https://mcp.example.com/mcp` with no token should return `401` with a `WWW-Authenticate` header.

## 5. Add the connector in Claude

1. On **claude.ai in a browser**, Settings → Connectors (or Plugins) → **Add custom connector**. Some Claude apps don't show the Advanced settings you need in step 3.
2. URL: `https://mcp.example.com/mcp`, exactly the same string as `METAMCP_RESOURCE_URL`.
3. Under **Advanced settings**, enter the Logto **App ID** as the OAuth Client ID and the **App secret** as the Client Secret. This is required: without it, Logto has no app to sign Claude in to.
4. Click **Connect**, sign in to Logto, and approve.

## Troubleshooting

MetaMCP doesn't log rejected requests, so its container logs stay quiet when sign-in fails. Look in these places instead:

- **Logto audit logs** (admin console → *Audit logs*): shows whether the login and the token exchange succeeded.
- **Nginx Proxy Manager access logs:** in the NPM container, `grep -h "anniemcp.example.com" /data/logs/proxy-host-*_access.log | tail`. Requests may be logged with `http` even when clients use https (for example behind a Cloudflare tunnel). The status code and response length tell you which check failed.

Common errors:

- **Logto page says `redirect_uris must contain members`:** the app Claude is using has no redirect URI saved. Check that the Client ID in Claude matches the app where you added the redirect, that it's under *Redirect URIs*, and that you saved.
- **"You signed in, but it then refused Claude's request" and a `403` of about 99 bytes:** that's `insufficient_scope`. Clear `METAMCP_AUTH_REQUIRED_SCOPES` and redeploy.
- **`403` with a short body (`origin_not_allowed`):** a browser-based client sent an `Origin` header. Add that origin to `METAMCP_ALLOWED_ORIGINS`. Claude's connector and desktop tools don't need this.

- **"Couldn't reach the MCP server" and Logto sees no traffic:** Claude couldn't find the metadata. Check step 4's metadata URL through your public hostname.
- **Sign-in works, then every call is 401:** the token's `aud` or `iss` doesn't match. `aud` must equal `METAMCP_RESOURCE_URL` byte for byte (watch for a trailing slash), and `iss` must equal `METAMCP_AUTH_ISSUER`. Decode a token at jwt.io to compare.
- **Other clients (Cursor, Claude Desktop config files):** they can sign in with OAuth through `npx mcp-remote https://mcp.example.com/mcp`. Add one Logto **Native** app with `http://localhost` and `http://127.0.0.1` redirects for all of them.
- **Going back to bearer mode:** clear `METAMCP_RESOURCE_URL` and `METAMCP_AUTH_ISSUER` and redeploy. Logto keeps running but goes unused.
