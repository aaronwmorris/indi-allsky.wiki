## Redirect URI
* `https://example.org/indi-allsky/login/oidc/callback`

## GitHub
GitHub requires a manual `userinfo` endpoint since it is not advertised in the discovery endpoint.  The username attribute can be either `login` or `email`

```json
  "LOCAL_AUTH_ENABLE" : true,
  "OIDC_ENABLE" : true,
  "OIDC_PROVIDER_NAME" : "GitHub",
  "OIDC_CLIENT_ID" : "xxxxxxxxxxxxxxxxxxxx",
  "OIDC_CLIENT_SECRET" : "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy",
  "OIDC_DISCOVERY_ENDPOINT" : "https://github.com/login/oauth/.well-known/openid-configuration",
  "OIDC_USERINFO_ENDPOINT" : "https://api.github.com/user",
  "OIDC_USERNAME_ATTRIBUTE" : "login",
  "OIDC_SCOPES" : "openid email profile offline_access",
  "OIDC_PKCE" : true,
  "OIDC_LOGO_URL" : "",
  "OIDC_ADMIN_GROUPS" : [],
  "OIDC_ADMIN_USERS" : [
    "github_username"
  ],
  "OIDC_ALLOWED_USERS" : [
    "github_username"
  ],
```

## Google
```json
  "LOCAL_AUTH_ENABLE" : true,
  "OIDC_ENABLE" : true,
  "OIDC_PROVIDER_NAME" : "Google",
  "OIDC_CLIENT_ID" : "xxxxxxxxxxxx-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com",
  "OIDC_CLIENT_SECRET" : "yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy",
  "OIDC_DISCOVERY_ENDPOINT" : "https://accounts.google.com/.well-known/openid-configuration",
  "OIDC_USERINFO_ENDPOINT" : "",
  "OIDC_USERNAME_ATTRIBUTE" : "email",
  "OIDC_SCOPES" : "openid email profile offline_access",
  "OIDC_PKCE" : true,
  "OIDC_LOGO_URL" : "",
  "OIDC_ADMIN_GROUPS" : [],
  "OIDC_ADMIN_USERS" : [
    "example@gmail.com"
  ],
  "OIDC_ALLOWED_USERS" : [
    "example@gmail.com"
  ],
```