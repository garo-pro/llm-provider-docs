# Managed authorization for plugins

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

ChatGPT supports the [Enterprise-Managed Authorization (EMA)](https://modelcontextprotocol.io/extensions/auth/enterprise-managed-authorization) extension for the Model Context Protocol (MCP). With managed authorization, members can use your plugin without a separate sign-in. Workspace admins can enable it for everyone with plugin access or for specific roles.

ChatGPT sends your OAuth token endpoint an Identity Assertion JWT Authorization Grant (ID-JAG) signed by OpenAI or Okta. Your authorization server returns an access token for the member. Your MCP server applies the same permissions as it would after an interactive sign-in.

## Join the plugin developer waitlist

Managed authorization is in beta for selected plugins in eligible ChatGPT Business and Enterprise workspaces.

**[Request beta access for your plugin](https://openai.com/form/managed-authorization-waitlist/)**

## How managed authorization works

An ID-JAG is a signed JSON Web Token (JWT) that identifies the member.

1. ChatGPT requests an identity assertion for the member from OpenAI or Okta.
2. The identity provider signs the assertion and returns it to ChatGPT.
3. ChatGPT sends the assertion to your OAuth token endpoint.
4. Your authorization server verifies the assertion, looks up the member, and returns an access token.
5. ChatGPT calls a tool with the access token. Your MCP server checks the member’s permissions and returns the result.

### Who signs the assertion

You can support OpenAI, Okta, or both at the same token endpoint. The workspace admin chooses an issuer during setup in ChatGPT.

| Identity source   | What the admin sets up                                                                                                                                                                                                              |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **OpenAI-issued** | The admin copies the workspace’s **Issuer URL** from ChatGPT into your app’s organization settings. OpenAI signs assertions for that workspace with or without single sign-on (SSO).                                                |
| **Okta-issued**   | Okta signs assertions for members who sign in to ChatGPT through Okta SAML SSO. The admin links the ChatGPT AI agent to the SAML app, configures your resource in Okta Cross App Access, and registers the Okta issuer in your app. |

## Set up OAuth discovery

Start with a remote MCP server that [supports OAuth over HTTPS](https://developers.openai.com/plugins/build/auth). ChatGPT uses managed authorization for tools that require OAuth.

1. In your MCP server’s Protected Resource Metadata, set `resource` to the server’s canonical URL, such as `https://mcp.example.com/mcp`. List the issuer URL of your authorization server in `authorization_servers`.

2. Publish `issuer` and `token_endpoint` in your authorization server metadata. Use the same URLs as in your plugin configuration, including paths and trailing slashes.

3. Accept the [JWT bearer grant](https://datatracker.ietf.org/doc/html/rfc7523) alongside your existing OAuth flows. Add `urn:ietf:params:oauth:grant-type:jwt-bearer` to `grant_types_supported`.

Here’s an example of the metadata at `https://auth.example.com/.well-known/oauth-authorization-server`.

```json
{
  "issuer": "https://auth.example.com",
  "token_endpoint": "https://auth.example.com/token",
  "grant_types_supported": [
    "authorization_code",
    "refresh_token",
    "urn:ietf:params:oauth:grant-type:jwt-bearer"
  ],
  "client_id_metadata_document_supported": true,
  "token_endpoint_auth_methods_supported": ["private_key_jwt"]
}
```

## Accept the token request

ChatGPT sends a form-encoded `POST` to your token endpoint (`Content-Type: application/x-www-form-urlencoded`). When you use `private_key_jwt`, the decoded form includes two signed tokens.

```text
grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer
assertion=<signed ID-JAG>
resource=https://mcp.example.com/mcp
client_id=https://chatgpt.com/oauth/client.json
client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
client_assertion=<signed OAuth client assertion>
```

- `assertion` identifies the member. Verify it with the identity provider’s signing keys. Its audience is your authorization server’s issuer URL (`https://auth.example.com`).

- `client_assertion` authenticates ChatGPT. Verify it with the keys at `jwks_uri` in [ChatGPT’s client metadata](https://chatgpt.com/oauth/client.json). Its audience is your token endpoint (`https://auth.example.com/token`).

### How ChatGPT chooses a client ID

ChatGPT uses the same OAuth client for setup and tool calls. If the saved method is `none`, ChatGPT checks whether your authorization server supports Client ID Metadata Documents (CIMD) and signed client assertions (`private_key_jwt`).

| OAuth configuration                                              | What ChatGPT sends to your token endpoint                                                                                                                                               |
| ---------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Client secret**                                                | The registered client ID and secret in the `Authorization` header (`client_secret_basic`) or the form body (`client_secret_post`).                                                      |
| `private_key_jwt` or `none` with both CIMD and signed assertions | [https://chatgpt.com/oauth/client.json](https://chatgpt.com/oauth/client.json) as the client ID, plus a signed `client_assertion`. |
| `none` with CIMD but no signed assertions                        | [https://chatgpt.com/oauth/public-client.json](https://chatgpt.com/oauth/public-client.json) as the client ID.                     |
| `none` without CIMD (`false` or omitted)                         | The client ID your server issued at registration, including IDs from dynamic client registration (DCR).                                                                                 |

Changes to your OAuth metadata can affect which client ID ChatGPT uses. If the ID changes, update your allowlists and Okta resource connections.

## Verify an OpenAI-issued assertion

### Register the workspace issuer

Each ChatGPT workspace has a unique **Issuer URL** in the form `https://auth.openai.com/issuers/{workspace_id}`. Let admins register this URL in your app’s organization settings.

For workspace `ws_example`, the issuer and discovery URLs look like this.

```text
Issuer
https://auth.openai.com/issuers/ws_example

OAuth authorization server metadata
https://auth.openai.com/.well-known/oauth-authorization-server/issuers/ws_example

OpenID Connect discovery
https://auth.openai.com/issuers/ws_example/.well-known/openid-configuration
```

Fetch either discovery document and match its `issuer` exactly to the URL the admin registered. Follow `jwks_uri` to the [OpenAI signing keys](https://auth.openai.com/.well-known/jwks.json).

### Check the claims

This example shows the decoded payload of an OpenAI-issued assertion. The `scope` claim requests `read` access, and `aud_tenant` contains the **Tenant ID** the admin entered in ChatGPT.

```json
{
  "iss": "https://auth.openai.com/issuers/ws_example",
  "sub": "u_7f83b2e1",
  "email": "user@example.com",
  "email_verified": true,
  "aud": "https://auth.example.com",
  "client_id": "https://chatgpt.com/oauth/client.json",
  "resource": "https://mcp.example.com/mcp",
  "aud_tenant": "org_123",
  "scope": "read",
  "iat": 1800000000,
  "exp": 1800000300,
  "jti": "f107521a5c674b9ea0d3c0cbee35e502"
}
```

Use your JWT library to [verify each ID-JAG](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-4.4.1). Return `invalid_grant` if any check fails.

1. **Verify the signature.** Match `iss` exactly to the registered issuer URL before fetching keys. Require `typ` to be `oauth-id-jag+jwt` and `alg` to be `RS256`. Verify the signature with the OpenAI key identified by `kid`.

2. **Check the audience and resource.** `aud` must contain only your authorization server’s issuer URL. Match `resource` to the requested MCP server.

3. **Verify the client.** For clients registered with a secret or signing key, verify the secret or the signature on `client_assertion`. Match `client_id` to the [authenticated OAuth client](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-identity-assertion-authz-grant-06#section-4.4).

4. **Check for expired or reused assertions.** OpenAI-issued assertions last five minutes. Check `iat` and `exp` against the current time and accept each `iss` and `jti` pair only once.

5. **Identify the organization.** Find exactly one organization that trusts `iss`. Include `aud_tenant` in the lookup whenever the assertion contains it or your app requires it.

6. **Find the member.** Match `iss` and `sub` to a single active account in that organization. To match by email, require `email_verified` to be `true`.

For Okta-issued assertions, use the signing keys and identity attributes from the customer’s registered Okta issuer. Apply the same checks for audience, resource, client, token lifetime, and reuse.

### Token response

Return a bearer token for the requested MCP resource. Grant only the scopes allowed by the signed `scope` claim, the member’s permissions, and the organization’s policies. Set `expires_in` to a positive number of seconds. When the token expires, ChatGPT exchanges a fresh assertion for a new access token.

```json
{
  "access_token": "<access_token>",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "read"
}
```

## Write a setup guide for admins

Publish a Help Center article that walks admins through setup in your app. OpenAI can link to the article from ChatGPT.

- List the issuers and plans you support, the admin roles needed for setup, and any domain or SSO requirements.

- Show admins where to register the issuer URL and how to revoke trust. Explain whether they need a **Tenant ID** and where to find it.

- For Okta, include the resource app, authorization server issuer, MCP resource identifier, and scopes. Show admins which client ID to enter for your resource and where to register the ChatGPT AI agent.

### When to use the tenant ID

Admins can enter a tenant ID when configuring a plugin. ChatGPT sends it as `aud_tenant`. If your app uses the issuer alone to identify the organization, admins can leave the field blank. ChatGPT then omits the claim.