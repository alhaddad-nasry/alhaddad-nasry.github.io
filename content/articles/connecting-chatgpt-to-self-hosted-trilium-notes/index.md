{
  "title": "Connecting ChatGPT to self-hosted Trilium Notes",
  "date": "2026-12-12",
  "draft": false,
  "tags": [
    "Trilium",
    "ChatGPT",
    "MCP",
    "Self-hosting",
    "Keycloak",
    "Agentgateway"
  ]
}

This guide connects ChatGPT to a self-hosted Trilium Notes server through **OpenAI Secure MCP Tunnel**, **Agentgateway**, and **Keycloak**. By the end, you’ll have tested a read-only connection and, optionally, enabled creating and appending to notes. Trilium’s MCP and ETAPI endpoints and both admin consoles stay off the public internet.

I tested the components together on an existing host. The steps below put them in the order I’d use on a fresh host; I haven’t replayed the entire sequence from scratch. Treat each verification check as a stop point. The configuration examples use placeholder names and paths.

```
MCP requests: ChatGPT → OpenAI tunnel → tunnel-client → Agentgateway → Trilium
OAuth:        ChatGPT/browser → HTTPS edge → Apache → Keycloak
Admin:        Your workstation → SSH → local Apache/Agentgateway listeners
```

**What this does not do:** The gateway restricts which tools ChatGPT can call, not which collections it can see. Trilium’s ETAPI credential in this setup is broad. For a reliable data boundary, connect a separate instance populated only with notes you’re willing to share. Notes returned by the connector go to OpenAI for processing. Cloudflare, if used as shown here, terminates TLS for the public sign-in hostname; origin TLS does not hide the sign-in traffic from Cloudflare. MCP note requests do not use that Cloudflare route.

## 0\. Prerequisites and example addresses

Start with a Linux host, Docker Engine and Compose v2, Apache with `ssl`, `headers`, `proxy` and `proxy_http`, an SSH login, a working Trilium server with native MCP support, and an off-server Trilium backup. This example uses an existing Cloudflare Tunnel for the sign-in hostname, including on a host behind carrier-grade NAT. You also need access to private custom MCP connections in ChatGPT and Secure MCP Tunnel in the OpenAI Platform. Confirm those options are available before starting.

| Purpose | Example |
| --- | --- |
| Public Keycloak sign-in | `https://login.example.com` |
| Private Keycloak admin | `https://login-admin.example.com:8445` |
| Apache OAuth origin, loopback only | `127.0.0.1:8444` |
| Keycloak backend, loopback only | `127.0.0.1:8180` |
| Gateway traffic and admin, loopback only | `127.0.0.1:4000` and `127.0.0.1:4001` |
| OpenID Connect realm, client, audience, role | `notes`, `notes-chatgpt`, `notes-gateway`, `notes-mcp-access` |

Replace every example hostname with one you control. Use different host ports if occupied. Reserve two working directories, one for Keycloak and one for Agentgateway. Keep them private and out of Git. Pin supported container releases and check vendor security updates before deployment. The examples name the releases used in the reference setup, not a recommendation to stay on those releases.

## 1\. Start Keycloak and PostgreSQL

In the Keycloak directory, create a mode-0600 `.env` file with `KEYCLOAK_DB_PASSWORD` and temporary values for `KC_BOOTSTRAP_ADMIN_USERNAME` and `KC_BOOTSTRAP_ADMIN_PASSWORD`. Use unique generated passwords. Set `KEYCLOAK_FRONTEND_URL=https://login-admin.example.com:8445` for the initial bootstrap; the public sign-in hostname comes later. The example includes the private admin URL in both hostname settings during bootstrap. In the Compose file below, `KEYCLOAK_TRUSTED_PROXY` must be the address Keycloak sees for the local proxy, typically the Compose bridge gateway with this host-port layout. You can read the bridge gateway after creating the network or starting the containers; update `.env` and recreate Keycloak **before** enabling any public route.

```yaml
services:
  postgres:
    image: postgres:17.12
    restart: unless-stopped
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: ${KEYCLOAK_DB_PASSWORD:?set in .env}
    volumes:
      - postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak -d keycloak"]
      interval: 10s
      timeout: 5s
      retries: 10
  keycloak:
    image: quay.io/keycloak/keycloak:26.8.2
    command: start
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://postgres:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: ${KEYCLOAK_DB_PASSWORD:?set in .env}
      KC_BOOTSTRAP_ADMIN_USERNAME: ${KC_BOOTSTRAP_ADMIN_USERNAME:-}
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${KC_BOOTSTRAP_ADMIN_PASSWORD:-}
      KC_HTTP_ENABLED: "true"
      KC_HOSTNAME: ${KEYCLOAK_FRONTEND_URL:?set in .env}
      KC_HOSTNAME_ADMIN: https://login-admin.example.com:8445
      KC_HOSTNAME_STRICT: "true"
      KC_PROXY_HEADERS: xforwarded
      KC_PROXY_TRUSTED_ADDRESSES: ${KEYCLOAK_TRUSTED_PROXY:-127.0.0.1}
    ports:
      - "127.0.0.1:8180:8080"
volumes:
  postgres-data:
```

```sh
docker compose config -q
docker compose up -d
docker compose ps
docker compose logs --tail 40 keycloak
docker inspect "$(docker compose ps -q keycloak)" \
  --format '{{range .NetworkSettings.Networks}}{{.Gateway}}{{end}}'
```

Set `KEYCLOAK_TRUSTED_PROXY` to the verified proxy address and run `docker compose up -d keycloak` again. Check the logs show Keycloak started in production mode. PostgreSQL should have no published host port. Do not open the service to the internet yet.

## 2\. Configure HTTPS and finish Keycloak bootstrap

Get the two certificates **before** opening the admin console. Keep both private keys on the server and readable only by the processes that need them.

*   **Private admin hostname:** Install [Certbot](https://certbot.eff.org/) and run `sudo certbot certonly --manual --preferred-challenges dns-01 -d login-admin.example.com`. When prompted, add the given TXT value at `_acme-challenge.login-admin.example.com` through your DNS provider. Check it with `dig +short TXT _acme-challenge.login-admin.example.com @1.1.1.1` before continuing. Let Certbot finish, then remove the challenge record. The certificate and key are under `/etc/letsencrypt/live/login-admin.example.com/`. This method needs manual renewal or a DNS automation hook. The hostname can appear in public certificate transparency logs even though you never route it publicly.
*   **Public OAuth origin:** Generate a key and CSR on the origin. In the Cloudflare zone, open **SSL/TLS → Origin Server → Create Certificate**, supply your own CSR, and issue the certificate for `login.example.com`. Save the resulting certificate as `login-origin.pem`. Download the matching [Cloudflare Origin CA root](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/) and save it as `origin-ca-root.pem` in the same example directory. It is the CA used by curl and cloudflared to verify Apache, not the origin leaf certificate.

```sh
sudo install -d -m 0755 /etc/ssl/example
sudo openssl req -new -newkey rsa:3072 -nodes \
  -keyout /etc/ssl/example/login-origin.key \
  -out /etc/ssl/example/login-origin.csr \
  -subj '/CN=login.example.com' \
  -addext 'subjectAltName=DNS:login.example.com'
sudo chmod 600 /etc/ssl/example/login-origin.key
```

On Debian or Ubuntu, run `sudo a2enmod ssl headers proxy proxy_http`. Put **only the two Listen lines** below in `/etc/apache2/conf-available/keycloak-listen.conf`. Put **both vhosts** in `/etc/apache2/sites-available/keycloak-proxy.conf`. Keep existing files unchanged and replace the example hostnames and certificate paths. Other distributions use different Apache configuration directories.

```
Listen 127.0.0.1:8444 https
Listen 127.0.0.1:8445 https

<VirtualHost 127.0.0.1:8444>
    ServerName login.example.com
    SSLEngine on
    SSLCertificateFile /etc/ssl/example/login-origin.pem
    SSLCertificateKeyFile /etc/ssl/example/login-origin.key

    ProxyRequests Off
    ProxyPassInherit Off
    ProxyPreserveHost On
    ProxyAddHeaders Off
    RequestHeader unset Forwarded
    RequestHeader unset X-Forwarded-For
    RequestHeader unset X-Forwarded-Prefix
    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-Host "login.example.com"
    RequestHeader set X-Forwarded-Port "443"

    <Location />
        Require all denied
    </Location>
    <LocationMatch "^/(realms/notes/|resources/)">
        Require local
    </LocationMatch>

    ProxyPass /realms/notes/ http://127.0.0.1:8180/realms/notes/
    ProxyPassReverse /realms/notes/ http://127.0.0.1:8180/realms/notes/
    ProxyPass /resources/ http://127.0.0.1:8180/resources/
    ProxyPassReverse /resources/ http://127.0.0.1:8180/resources/
</VirtualHost>

<VirtualHost 127.0.0.1:8445>
    ServerName login-admin.example.com
    SSLEngine on
    SSLCertificateFile /etc/letsencrypt/live/login-admin.example.com/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/login-admin.example.com/privkey.pem

    ProxyRequests Off
    ProxyPassInherit Off
    ProxyPreserveHost On
    ProxyAddHeaders Off
    RequestHeader unset Forwarded
    RequestHeader unset X-Forwarded-For
    RequestHeader unset X-Forwarded-Prefix
    RequestHeader set X-Forwarded-Proto "https"
    RequestHeader set X-Forwarded-Host "login-admin.example.com"
    RequestHeader set X-Forwarded-Port "8445"

    <Location />
        Require local
    </Location>
    ProxyPass / http://127.0.0.1:8180/
    ProxyPassReverse / http://127.0.0.1:8180/
</VirtualHost>
```

Enable the files and verify Apache accepts them:

```sh
sudo a2enconf keycloak-listen
sudo a2ensite keycloak-proxy
sudo apache2ctl configtest && sudo systemctl reload apache2
sudo ss -ltn 'sport = :8444 or sport = :8445'
```

Both listeners should be on `127.0.0.1` only. Test the private admin listener from the server before configuring any public route. This request uses normal certificate verification:

```sh
curl --noproxy '*' -fsS \
  --resolve login-admin.example.com:8445:127.0.0.1 \
  https://login-admin.example.com:8445/realms/master/.well-known/openid-configuration \
  | python3 -c 'import json, sys; print(json.load(sys.stdin)["issuer"])'
```

Expect `https://login-admin.example.com:8445/realms/master`. From your workstation:

```sh
ssh -N -L 127.0.0.1:8445:127.0.0.1:8445 operator@server.example.com
```

Resolve `login-admin.example.com` to `127.0.0.1` on that workstation and open `https://login-admin.example.com:8445/admin/`. On a fresh installation, follow [Keycloak’s bootstrap and recovery procedure](https://www.keycloak.org/server/bootstrap-admin-recovery) if the temporary admin cannot sign in. Do that through the private listener, not by making the master realm public.

1.  In the **master** realm, create a permanent administrator, configure two-factor authentication, and verify a fresh admin login before deleting the temporary account. Set **Realm settings → General → Frontend URL** in the **master** realm to `https://login-admin.example.com:8445`. Remove both bootstrap environment entries from Compose and both values from `.env`. Verify a fresh login with the permanent administrator before proceeding.
2.  Create realm `notes`. Under **Realm settings → Login**, leave self-registration off. Create an ordinary user, set a password, enroll two-factor authentication, and create realm role `notes-mcp-access`. Assign it to that user.
3.  Change `KEYCLOAK_FRONTEND_URL` in `.env` to `https://login.example.com`. Keep `KC_HOSTNAME_ADMIN` and the master realm's Frontend URL private. Recreate Keycloak with `docker compose config -q && docker compose up -d keycloak`. Repeat the private issuer test and the fresh admin login. The private master issuer must **not** switch to the public hostname.
4.  Check the public-facing Apache vhost from the server before routing it through Cloudflare. Don't use `-k`. These requests should return `200`, `403`, and `403` respectively:

```sh
for path in /realms/notes/.well-known/openid-configuration \
            /admin/ /realms/master/.well-known/openid-configuration; do
  printf '%s: ' "$path"
  curl --noproxy '*' -sS -o /dev/null -w '%{http_code}\n' \
    --cacert /etc/ssl/example/origin-ca-root.pem \
    --resolve login.example.com:8444:127.0.0.1 \
    "https://login.example.com:8444$path"
done
```

5.  Add **only** `login.example.com` to your existing Cloudflare Tunnel’s public application routes. Set the service URL to `https://127.0.0.1:8444`, set **HTTP Host Header** and **Origin Server Name** to `login.example.com`, and configure the Origin CA trust bundle on the connector. Keep TLS verification enabled. Do not route the private admin hostname, Keycloak’s raw HTTP port, or either Agentgateway listener through Cloudflare.

**Before continuing:** Repeat the three path checks against `https://login.example.com` from outside the server, using ordinary public TLS and no `--resolve` override. Check the published discovery document:

```sh
curl -fsS https://login.example.com/realms/notes/.well-known/openid-configuration \
  | python3 -c 'import json, sys; d=json.load(sys.stdin); print(*(d[k] for k in ("issuer", "authorization_endpoint", "token_endpoint", "jwks_uri")), sep="\n")'
```

All four must use `https://login.example.com`, and the issuer must be `https://login.example.com/realms/notes`. Verify ordinary sign-in and 2FA at `/realms/notes/account/`. Run the database backup from the Keycloak Compose directory:

```sh
umask 077
mkdir -p backups
backup="backups/keycloak-$(date +%F-%H%M%S).dump"
docker compose exec -T postgres pg_dump -U keycloak -d keycloak -Fc > "$backup" &&
  docker compose exec -T postgres pg_restore --list < "$backup" >/dev/null
```

Store a protected copy off-server. Listing an archive checks readability, not recoverability; test a restore separately.

## 3\. Start Agentgateway and a disposable MCP backend

In the Agentgateway directory, create `config/`, `secrets/`, and `mcp-test/`. Restrict secret access to the account running Compose. In its `.env`, set `LOCAL_UID` and `LOCAL_GID` to the output of `id -u` and `id -g`. Create `mcp-test/server.py`:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP(
    "Setup test", host="0.0.0.0", port=8000,
    stateless_http=True, json_response=True,
)

@mcp.tool()
def read_test_note() -> str:
    """Return a fixed string for checking the private connection."""
    return "Private MCP connection test successful."

@mcp.tool()
def deny_test_marker() -> str:
    """Harmless fixture used to verify that the policy denies unlisted tools."""
    return "Unexpected: the denied test tool ran."

mcp.run(transport="streamable-http")
```

Create `mcp-test/Dockerfile`:

```dockerfile
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir mcp==1.30.0
COPY --chmod=0444 server.py .
USER 65534:65534
CMD ["python", "server.py"]
```

Create `compose.yaml`:

```yaml
services:
  agentgateway:
    image: cr.agentgateway.dev/agentgateway:v1.8.1
    restart: unless-stopped
    user: "${LOCAL_UID}:${LOCAL_GID}"
    ports:
      - "127.0.0.1:4000:4000"
      - "127.0.0.1:4001:4001"
    volumes:
      - ./config:/config
  mcp-test:
    build: ./mcp-test
    restart: unless-stopped
    read_only: true
    tmpfs:
      - /tmp
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
```

Start both with `docker compose up -d --build`. Check the gateway reports ready and the test service starts. Open `http://127.0.0.1:4000/ui` over SSH forwarding; don't expose it publicly. Enable MCP. Under **Traffic → Gateways**, add an HTTP management gateway on port 4001. Under **Settings → UI**, move the UI to that gateway. Update the SSH forward to port 4001 and open `/ui` there.

Generate a bcrypt password file interactively using `htpasswd -c -B -C 12 config/ui.htpasswd gateway-admin` and restrict it to the gateway’s runtime user. Under **Settings → UI → Basic auth policy**, set:

```yaml
mode: strict
htpasswd:
  file: /config/ui.htpasswd
realm: Gateway administration
```

On the server, unauthenticated `/ui` should return `404` on port 4000 and `401` on 4001. In **MCP → Servers**, add target `gateway-test`, transport **Streamable HTTP**, URL `http://mcp-test:8000/mcp`. The test service has no Trilium token, no mounted data, and no published host port.

## 4\. Configure OAuth, then connect the tunnel

There are two names to keep straight: `notes-chatgpt` is the client Keycloak authenticates; `notes-gateway` is the token audience Agentgateway requires.

Configure the gateway against the disposable backend **before** starting the tunnel. You can configure its expected client and audience before creating that client in Keycloak.

1.  In Agentgateway, enable **strict MCP authentication**. Set **Issuer** to `https://login.example.com/realms/notes`, **Audience** to `notes-gateway`, and **Remote JWKS URL** to the discovery document’s `jwks_uri`. Configure protected-resource metadata:

```yaml
resource: http://agentgateway:4000/mcp
authorizationServers:
  - https://login.example.com/realms/notes
scopesSupported:
  - openid
bearerMethodsSupported:
  - header
```

2.  In **Access → Authorization**, add an **Allow** rule for the dedicated client and role. In the CEL editor, paste the expression without a YAML key:

```
jwt.azp == "notes-chatgpt" && "notes-mcp-access" in jwt.realm_access.roles
```

3.  Under **MCP → MCP authorization**, add an **Allow** rule with `mcp.tool.target == "gateway-test" && mcp.tool.name == "read_test_note"`. Leave `deny_test_marker` deliberately unlisted. Do not leave a blanket allow rule on the route.

```sh
curl -si http://127.0.0.1:4000/mcp
curl -fsS http://127.0.0.1:4000/.well-known/oauth-protected-resource/mcp \
  | python3 -m json.tool
```

Expect `401` with a bearer challenge on `/mcp`, and protected-resource metadata naming your issuer on the second request. Do not start the tunnel if anonymous access succeeds.

4.  In [OpenAI Platform settings](https://platform.openai.com/settings/organization/tunnels), create a private tunnel and associate it with the **target ChatGPT workspace**. Creating or managing the tunnel requires **Tunnels Read + Manage**. Running the tunnel client or selecting the tunnel in ChatGPT requires **Tunnels Read + Use**. Use a dedicated runtime key with the minimum tunnel-use permission, not an organization admin key. If the key UI offers **Read** and **Use** as levels, choose **Use** for the key; it doesn’t remove the separate requirement for the account or role to have Read and Use. See [OpenAI tunnel permissions](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels).
5.  Enter the runtime key into `secrets/openai-runtime-key` with mode 0600, owned by the runtime user. Never put it in Compose or Git. Set `OPENAI_TUNNEL_ID` in `.env` to the ID from Platform. Add the service at the same level as `agentgateway` and `mcp-test`:

```yaml
  tunnel-client:
    image: ghcr.io/openai/tunnel-client:v0.0.22
    restart: unless-stopped
    user: "${LOCAL_UID}:${LOCAL_GID}"
    command:
      - run
      - --control-plane.api-key=file:/run/secrets/openai-runtime-key
      - --mcp.oauth-trusted-origin=https://login.example.com
      - --harpoon.oauth-forward-origin=https://login.example.com
    environment:
      CONTROL_PLANE_TUNNEL_ID: "${OPENAI_TUNNEL_ID:?set in .env}"
      MCP_SERVER_URL: http://agentgateway:4000/mcp
    volumes:
      - ./secrets/openai-runtime-key:/run/secrets/openai-runtime-key:ro
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
```

Validate the merged file with `docker compose config -q`, then start it with `docker compose up -d tunnel-client`. Check `docker compose logs --tail 30 tunnel-client` for a successful connection and polling. A startup `401` while discovering the protected resource can be normal; a real tool call is the deciding check. Use the narrow OAuth origin shown, not a generic forwarding destination. Check the [official tunnel guide](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels) and your installed client’s options if using another release.

### Register the OAuth client and finish the ChatGPT app

1.  With the tunnel online, begin adding a custom MCP app in ChatGPT. Select **Tunnel**, choose your tunnel, then open **OAuth → Advanced OAuth settings → User-Defined OAuth Client**. Copy the exact callback URL displayed for this app.
2.  In Keycloak’s `notes` realm, create OpenID Connect client `notes-chatgpt`. Turn on **Client authentication** and **Standard flow**. Require **PKCE S256**. Turn off direct access grants, implicit flow, and service accounts. Set **Valid redirect URIs** to the one exact callback. Under **Client scopes → notes-chatgpt-dedicated**, add an **Audience** mapper: **Included Custom Audience** `notes-gateway`, **Add to access token** on, **Add to ID token** off. Verify that the ordinary account’s realm role is available in the access-token claims. Copy the client secret directly into the ChatGPT connector form.
3.  Complete the form using the following values:

| Field | Value |
| --- | --- |
| Connection | Tunnel; select the private tunnel just configured |
| OAuth client | User-Defined; client ID `notes-chatgpt` and secret from Keycloak |
| Token endpoint authentication | `client_secret_basic` |
| Authorization server base | The discovery document’s issuer |
| Authorization and token URLs | `authorization_endpoint` and `token_endpoint` from discovery |
| Scopes | `openid`; no extra scopes needed for this example |
| PKCE | S256 |
| Registration URL and Resource | Leave blank for this manual Keycloak client |

Confirm the callback still matches exactly. Sign in as the ordinary realm user, complete 2FA, and invoke the fixed-string tool. **Before adding any notes, verify it returns “Private MCP connection test successful.”** Verify `deny_test_marker` is not listed. If you already have an authorized diagnostic MCP client for this OAuth configuration, use that authenticated session to call `deny_test_marker` directly: expect denial and never the fixture string. Do not export ChatGPT’s tokens or change the policy merely to run the test. If you only checked discovery, record that narrower result; it does not prove call-time enforcement. If the allowed tool doesn’t work, fix sign-in or discovery before moving on.

## 5\. Add Trilium read-only

1.  Stop the tunnel client before changing backends: `docker compose stop tunnel-client`. In Trilium, enable MCP under **Options → AI/LLM** and create a dedicated token under **Options → ETAPI**. Put it in `config/trilium-etapi-token` with mode 0600, readable by the Agentgateway runtime user.
2.  Set the gateway backend named `trilium` to **Streamable HTTP**, with the _server’s_ private MCP URL. It must resolve and be reachable from the gateway container. Use the service name on a shared private Docker network, or an approved host bridge address if Trilium runs on the host. Don’t use the workstation’s localhost URL or the public notes hostname.
3.  In the backend’s authentication settings, tell Agentgateway to inject the file-backed token into requests to Trilium:

```yaml
backendAuth:
  key:
    value:
      file: /config/trilium-etapi-token
```

4.  If the Trilium UI is already public, block `/mcp` and `/etapi` and their descendants at the public proxy. Keep other required UI and sync routes. From outside the network, check the public paths if a public UI already exists:

```sh
for path in /mcp /etapi/app-info; do
  printf '%s: ' "$path"
  curl -sS -o /dev/null -w '%{http_code}\n' "https://notes.example.com$path"
done
```

With an explicit block rule, expect `403` for both. Also confirm the origin cannot be reached directly from untrusted networks and desktop sync still works. Refer to the [Trilium MCP documentation](https://docs.triliumnotes.org/user-guide/llm/mcp) for the installed version’s paths. 5. Add a separate, explicit **MCP authorization** rule. Verify the name of each tool in your installed release; this was the starting allowlist in my setup:

```
mcp.tool.target == "trilium" && mcp.tool.name in [
  "search_notes", "get_note", "get_note_content",
  "get_child_notes", "get_subtree"
]
```

Restart the tunnel, refresh the app's tool list, then read an intentionally harmless Trilium note. Check that the app has only the expected read operations and the temporary test tool. Verify that an authenticated client without the required role is rejected and that unlisted tools remain denied. A missing tool in the UI is not proof that the policy rejects requests for it.

## 6\. Optional: enable controlled writing

To allow additive writing, add only `create_note` and `append_to_note` to the Trilium rule. Refresh the app and test both against a disposable note with your explicit approval. Leave overwrite, delete, move, rename, and attribute changes denied. App-side approvals are separate from gateway rules; gateway permissions do not make every write appropriate.

## 7\. Remove the test service even if you stay read-only

Before cleanup, preserve a protected copy of the gateway configuration so you can roll back, separate from your off-server Trilium backup. Stop the tunnel client, then remove the `gateway-test` rule and backend from Agentgateway. While `mcp-test` is **still defined** in Compose, remove only that container:

```sh
docker compose stop tunnel-client
docker compose stop mcp-test
docker compose rm -f mcp-test
```

Delete only the `mcp-test` service definition from Compose, validate with `docker compose config -q`, and start `tunnel-client` again. Refresh the ChatGPT app. Confirm the test tool is gone and read the disposable Trilium note again. Don’t run a project-wide teardown.

Keep encrypted backups, test recovery separately, track certificate and credential renewal, and review logs for accidental note or secret capture. To disconnect the integration, stop the tunnel and revoke the dedicated credentials. Never publish configuration exports or unredacted screenshots from the live instance.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Keycloak discovery advertises HTTP instead of HTTPS | Check the configured public hostname, the proxy's forwarded headers, and the proxy address Keycloak trusts. Fix the issuer before registering the app. |
| OAuth discovery or app creation fails | Compare the issuer, authorization endpoint, token endpoint, callback, and client-authentication method. Try the explicit manual settings above rather than weakening auth. |
| Refresh tools still fails or the old list remains | Reconnect the existing ChatGPT app account, then refresh. In my setup this worked without changing the allowlist. |
| Anonymous request returns 401 | Expected on the protected MCP listener. Test the authenticated fixed-string tool before making any changes. |
| Synthetic service reports permission denied | Check the container user can read the copied Python file without granting it write access. |
| Read succeeds but a write tool is missing | Check the tool allowlist and app refresh. Leave it denied if you intended read-only access. |

References: [OpenAI Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels) · [Keycloak production configuration](https://www.keycloak.org/server/configuration-production) · [Keycloak proxy configuration](https://www.keycloak.org/server/reverseproxy) · [Agentgateway MCP authentication](https://agentgateway.dev/docs/standalone/latest/documentation/configuration/security/authentication/mcp-authn/) · [Agentgateway tool authorization](https://agentgateway.dev/docs/standalone/latest/documentation/configuration/security/authorization/mcp-authz/) · [Trilium MCP](https://docs.triliumnotes.org/user-guide/llm/mcp).

## Related reading

[Building a personal blog with Trilium Notes, Hugo and GitHub Pages](https://alhaddad-nasry.github.io/articles/trilium-hugo-github-pages/) covers the publishing side: writing in Trilium, previewing an export privately in Hugo, and publishing only approved articles.
