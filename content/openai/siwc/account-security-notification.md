# Account security notification

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Account security notifications use the OpenID Connect (OIDC) Back-Channel Logout
protocol. OpenAI sends your backend a signed Logout Token to request user or
session logout. Your app must validate the token and end the sessions it identifies.

1. **OpenAI** sends a signed request.
2. **Your server** verifies the token.
3. **Your app** ends matching sessions.

## User and session logout

Notifications can request user logout or session logout. Check `sub` and `sid`
to determine which sessions to end.

| Scope          | Claims                        | Sessions to end                                              |
| -------------- | ----------------------------- | ------------------------------------------------------------ |
| User logout    | `sub`, without `sid`          | All of the user's app sessions, across browsers and devices. |
| Session logout | `sid`, with an optional `sub` | Only the sessions associated with that `sid`.                |

## What the token contains

A Logout Token is a signed JSON Web Token (JWT). Its claims identify your app
and the user or session to sign out. The server-to-server request doesn't include
a browser cookie.

This decoded example targets one session. A user logout has the same format
with `sub` and no `sid`. The IDs and timestamps are illustrative.

Header:

```json
{
  "alg": "RS256",
  "kid": "example-signing-key",
  "typ": "logout+jwt"
}
```

Payload:

```json
{
  "iss": "https://auth.openai.com",
  "aud": "oaiapp_EXAMPLE",
  "sub": "example-openai-subject",
  "sid": "example-openai-session",
  "iat": 1791442800,
  "exp": 1791442920,
  "jti": "unique-logout-token-id",
  "events": {
    "http://schemas.openid.net/event/backchannel-logout": {}
  }
}
```

| Claim         | Description                                                                               |
| ------------- | ----------------------------------------------------------------------------------------- |
| `iss`         | The OpenAI issuer that signed the token.                                                  |
| `aud`         | Your application's OpenAI client ID.                                                      |
| `sub`         | The user's subject from sign-in. Required for user logout and optional with `sid`.        |
| `sid`         | The session identifier from sign-in. Limits logout to matching sessions.                  |
| `iat` / `exp` | Issuance and expiration times in Unix seconds. The maximum token lifetime is 120 seconds. |
| `jti`         | A unique token ID for replay detection.                                                   |
| `events`      | The logout instruction. The event value is an empty object.                               |

A Logout Token is only an instruction to end sessions. It can't be used to sign
in or access account data. It contains no `nonce`, email address, conversation
content, or reason for the security action.

## 1. Create your endpoint

Create a public HTTPS endpoint that accepts POST requests. OpenAI sends the
signed token in the `logout_token` form field:

```http
POST /oidc/automatic-logout HTTP/1.1
Host: partner.example.com
Content-Type: application/x-www-form-urlencoded

logout_token=<signed-JWT>
```

Parse the body as form data and require exactly one nonempty `logout_token`.
Your endpoint must accept requests without a browser login or redirect.

## 2. Verify the token and end sessions

Verify the token's signature, issuer, audience, expiry, and logout event before
ending sessions. At sign-in, store the verified issuer, client ID, and `sub` with
the user's local account. Store the verified ID token's `sid` with the app
session when provided.

- **With `sid`:** Find sessions by issuer, client ID, and `sid`. If `sub` is also present, check that the sessions belong to that user. An unknown `sid` must not trigger user logout.
- **Without `sid`:** Find the user by issuer, client ID, and `sub`, and end all their app sessions.

Revoke matching sessions and credentials that can renew them. Enforce revocation
on every server that accepts sessions.

<details>
  <summary>Example: Validate a Logout Token</summary>

The examples allow five seconds of clock tolerance. Set the client ID to your registered app’s client ID.




Install `PyJWT[crypto]` for Python.







For TypeScript, install `jose`. Save the complete source as `automatic-logout.ts` and pass the signed token through standard input to `node --experimental-strip-types automatic-logout.ts`. The command verifies the token; session revocation belongs in your application.




Fetch signing keys from the configured OpenAI JWKS endpoint
(`https://auth.openai.com/.well-known/jwks.json`) and support key rotation.
Never use a key URL supplied in the token. For staging, use
`https://auth.api.openai.org` as the issuer and
`https://auth.api.openai.org/.well-known/jwks.json` as its JWKS endpoint.

```typescript
import { createRemoteJWKSet, decodeProtectedHeader, jwtVerify } from "jose";

const ISSUER = "https://auth.openai.com";
const CLIENT_ID = "oaiapp_example";
const CLOCK_TOLERANCE = 5;
const LOGOUT_EVENT = "http://schemas.openid.net/event/backchannel-logout";
const jwks = createRemoteJWKSet(
  new URL("https://auth.openai.com/.well-known/jwks.json")
);

const nonempty = (value: unknown): value is string =>
  typeof value === "string" && value.trim().length > 0;

export async function verifyLogoutToken(logoutToken: string) {
  const header = decodeProtectedHeader(logoutToken);
  if (
    header.alg !== "RS256" ||
    header.typ !== "logout+jwt" ||
    !nonempty(header.kid)
  ) {
    throw new Error("Invalid Logout Token header");
  }
  // Only the configured JWKS is trusted; never follow token-supplied key URLs.
  const { payload } = await jwtVerify(logoutToken, jwks, {
    algorithms: ["RS256"],
    issuer: ISSUER,
    audience: CLIENT_ID,
    requiredClaims: ["iss", "aud", "iat", "exp", "jti", "events"],
    clockTolerance: CLOCK_TOLERANCE,
    maxTokenAge: 120,
  });
  const { iat, exp, events } = payload;
  const now = Date.now() / 1000;
  if (
    typeof iat !== "number" ||
    !Number.isFinite(iat) ||
    typeof exp !== "number" ||
    !Number.isFinite(exp) ||
    iat > now + CLOCK_TOLERANCE ||
    exp <= iat ||
    exp > iat + 120 ||
    (!("sub" in payload) && !("sid" in payload)) ||
    ("sub" in payload && !nonempty(payload.sub)) ||
    ("sid" in payload && !nonempty(payload.sid)) ||
    !nonempty(payload.jti) ||
    !events ||
    typeof events !== "object" ||
    Array.isArray(events) ||
    !(LOGOUT_EVENT in events) ||
    "nonce" in payload
  ) {
    throw new Error("Invalid Logout Token claims");
  }
  const event = (events as Record<string, unknown>)[LOGOUT_EVENT];
  if (
    !event ||
    typeof event !== "object" ||
    Array.isArray(event) ||
    Object.keys(event).length
  ) {
    throw new Error("Invalid logout event");
  }
  return payload;
}
// Read the sensitive token from stdin, not command-line arguments or logs.
let token = "";
for await (const chunk of process.stdin) {
  token += chunk;
  if (Buffer.byteLength(token) > 65536)
    throw new Error("Logout Token is too large");
}
await verifyLogoutToken(token.trim());
console.log(
  "Logout Token verified; use the returned claims to revoke app sessions."
);
```

```python
import math
import time

import jwt
from jwt import PyJWKClient

ISSUER = "https://auth.openai.com"
CLIENT_ID = "oaiapp_example"
CLOCK_TOLERANCE = 5  # Example: allow five seconds of clock skew.
LOGOUT_EVENT = "http://schemas.openid.net/event/backchannel-logout"
jwks = PyJWKClient("https://auth.openai.com/.well-known/jwks.json", timeout=5)


def nonempty_string(value):
    return isinstance(value, str) and bool(value.strip())


def numeric_date(value):
    return type(value) is int or (type(value) is float and math.isfinite(value))


def verify_logout_token(logout_token):
    header = jwt.get_unverified_header(logout_token)
    if (
        header.get("alg") != "RS256"
        or header.get("typ") != "logout+jwt"
        or not nonempty_string(header.get("kid"))
    ):
        raise jwt.InvalidTokenError("Invalid Logout Token header")

    # Read keys only from the configured JWKS URL, then verify the signature.
    signing_key = jwks.get_signing_key(header["kid"])
    claims = jwt.decode(
        logout_token,
        signing_key.key,
        algorithms=["RS256"],
        issuer=ISSUER,
        audience=CLIENT_ID,
        options={
            "require": ["iss", "aud", "iat", "exp", "jti", "events"],
            # Check time claims below without coercing strings or booleans.
            "verify_iat": False,
            "verify_exp": False,
            "verify_nbf": False,
        },
    )

    now = time.time()
    issued_at, expires_at = claims["iat"], claims["exp"]
    not_before = claims.get("nbf", now)
    events = claims["events"]
    if (
        not numeric_date(issued_at)
        or not numeric_date(expires_at)
        or not now - 120 - CLOCK_TOLERANCE <= issued_at <= now + CLOCK_TOLERANCE
        or not issued_at < expires_at <= issued_at + 120
        or expires_at <= now - CLOCK_TOLERANCE
        or not numeric_date(not_before)
        or not_before > now + CLOCK_TOLERANCE
        or not ("sub" in claims or "sid" in claims)
        or ("sub" in claims and not nonempty_string(claims["sub"]))
        or ("sid" in claims and not nonempty_string(claims["sid"]))
        or not nonempty_string(claims["jti"])
        or not isinstance(events, dict)
        or events.get(LOGOUT_EVENT) != {}
        or "nonce" in claims
    ):
        raise jwt.InvalidTokenError("Invalid Logout Token")

    return claims
```

```go
import (
	"context"
	"crypto/rsa"
	"encoding/base64"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"log"
	"math"
	"math/big"
	"net/http"
	"os"
	"strings"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

const issuer = "https://auth.openai.com"
const clientID = "oaiapp_example"
const jwksURL = "https://auth.openai.com/.well-known/jwks.json"
const logoutEvent = "http://schemas.openid.net/event/backchannel-logout"
const clockTolerance = 5.0

var errSigningKeys = errors.New("signing keys unavailable")

var httpClient = &http.Client{
	Timeout:       5 * time.Second,
	CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse },
}

// Resolve keys only from the configured issuer, never a URL supplied by a token.
func signingKey(ctx context.Context, token *jwt.Token) (any, error) {
	kid, ok := token.Header["kid"].(string)
	if token.Method != jwt.SigningMethodRS256 || !ok || strings.TrimSpace(kid) == "" {
		return nil, errors.New("invalid Logout Token signing header")
	}
	ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()
	request, err := http.NewRequestWithContext(ctx, http.MethodGet, jwksURL, nil)
	if err != nil {
		return nil, err
	}
	response, err := httpClient.Do(request)
	if err != nil {
		return nil, fmt.Errorf("%w: %v", errSigningKeys, err)
	}
	defer response.Body.Close()
	if response.StatusCode != http.StatusOK {
		return nil, errSigningKeys
	}
	var keys struct {
		Keys []struct{ Kid, Kty, Alg, Use, N, E string }
	}
	data, err := io.ReadAll(io.LimitReader(response.Body, 1<<20))
	if err != nil {
		return nil, fmt.Errorf("%w: %v", errSigningKeys, err)
	}
	if err := json.Unmarshal(data, &keys); err != nil {
		return nil, errSigningKeys
	}
	var selected *rsa.PublicKey
	for _, key := range keys.Keys {
		if key.Kid != kid {
			continue
		}
		if selected != nil || key.Kty != "RSA" || (key.Alg != "" && key.Alg != "RS256") || (key.Use != "" && key.Use != "sig") {
			return nil, errors.New("invalid signing key")
		}
		n, err := base64.RawURLEncoding.DecodeString(key.N)
		if err != nil {
			return nil, errors.New("invalid RSA modulus")
		}
		e, err := base64.RawURLEncoding.DecodeString(key.E)
		if err != nil || len(e) == 0 || len(e) > 4 {
			return nil, errors.New("invalid RSA exponent")
		}
		exponent := new(big.Int).SetBytes(e).Int64()
		modulus := new(big.Int).SetBytes(n)
		if modulus.BitLen() < 2048 || exponent < 3 || exponent > 2147483647 || exponent%2 == 0 {
			return nil, errors.New("invalid RSA key")
		}
		selected = &rsa.PublicKey{N: modulus, E: int(exponent)}
	}
	if selected == nil {
		return nil, errSigningKeys
	}
	return selected, nil
}

func numericDate(value any) (float64, bool) {
	number, ok := value.(json.Number)
	if !ok {
		return 0, false
	}
	result, err := number.Float64()
	return result, err == nil && !math.IsNaN(result) && !math.IsInf(result, 0)
}

func nonemptyString(value any) bool {
	text, ok := value.(string)
	return ok && strings.TrimSpace(text) != ""
}

func verifyLogoutToken(ctx context.Context, rawToken string) (jwt.MapClaims, error) {
	claims := jwt.MapClaims{}
	_, err := jwt.ParseWithClaims(rawToken, claims, func(token *jwt.Token) (any, error) {
		if token.Header["typ"] != "logout+jwt" {
			return nil, errors.New("invalid Logout Token type")
		}
		return signingKey(ctx, token)
	}, jwt.WithValidMethods([]string{"RS256"}), jwt.WithIssuer(issuer), jwt.WithAudience(clientID), jwt.WithExpirationRequired(), jwt.WithJSONNumber(), jwt.WithLeeway(5*time.Second))
	if err != nil {
		if errors.Is(err, errSigningKeys) {
			return nil, errSigningKeys
		}
		return nil, errors.New("invalid Logout Token")
	}
	issuedAt, validIssued := numericDate(claims["iat"])
	expiresAt, validExpires := numericDate(claims["exp"])
	now := float64(time.Now().Unix())
	notBefore := now
	validNotBefore := true
	if value, present := claims["nbf"]; present {
		notBefore, validNotBefore = numericDate(value)
	}
	events, validEvents := claims["events"].(map[string]any)
	event, validEvent := events[logoutEvent].(map[string]any)
	subject, hasSubject := claims["sub"]
	session, hasSession := claims["sid"]
	_, hasNonce := claims["nonce"]
	if !validIssued || !validExpires || issuedAt < now-120-clockTolerance || issuedAt > now+clockTolerance ||
		expiresAt <= issuedAt || expiresAt > issuedAt+120 || expiresAt <= now-clockTolerance ||
		!validNotBefore || notBefore > now+clockTolerance || !nonemptyString(claims["jti"]) ||
		!validEvents || !validEvent || len(event) != 0 || hasNonce || (!hasSubject && !hasSession) ||
		(hasSubject && !nonemptyString(subject)) || (hasSession && !nonemptyString(session)) {
		return nil, errors.New("invalid Logout Token claims")
	}
	// The receiver must atomically reject repeated jti values until exp plus clock
	// tolerance and invalidate matching application sessions using the verified sub/sid.
	return claims, nil
}
```

```java
import com.auth0.jwt.JWT;
import com.auth0.jwt.algorithms.Algorithm;
import com.auth0.jwt.interfaces.DecodedJWT;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.io.InputStream;
import java.math.BigInteger;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.security.KeyFactory;
import java.security.interfaces.RSAPublicKey;
import java.security.spec.RSAPublicKeySpec;
import java.time.Duration;
import java.time.Instant;
import java.util.Base64;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

// Replace with your approved registration. These are application-owned OAuth helpers.
private static final String CLIENT_ID = "oaiapp_example";
private static final String ISSUER = "https://auth.openai.com";
private static final String JWKS_URL = ISSUER + "/.well-known/jwks.json";
private static final ObjectMapper JSON = new ObjectMapper();
private static final HttpClient HTTP =
    HttpClient.newBuilder()
        .connectTimeout(Duration.ofSeconds(5))
        .followRedirects(HttpClient.Redirect.NEVER)
        .build();

// HTTP request timers stop at headers; bound body consumption separately.
static byte[] readBody(InputStream body, Duration timeout) throws Exception {
  var reader =
      Executors.newSingleThreadExecutor(
          task -> {
            Thread thread = new Thread(task, "oauth-body-reader");
            thread.setDaemon(true);
            return thread;
          });
  try (body) {
    var result =
        reader.submit(
            () -> {
              byte[] bytes = body.readNBytes((1 << 20) + 1);
              if (bytes.length > (1 << 20))
                throw new IllegalArgumentException("Response too large");
              return bytes;
            });
    try {
      return result.get(timeout.toMillis(), TimeUnit.MILLISECONDS);
    } finally {
      result.cancel(true);
    }
  } finally {
    reader.shutdownNow();
  }
}

// Only trust the configured issuer's keys, never token-supplied jku or x5u URLs.
private static RSAPublicKey signingKey(DecodedJWT token) throws Exception {
  if (!"RS256".equals(token.getAlgorithm())
      || token.getKeyId() == null
      || token.getKeyId().isBlank()) throw new IllegalArgumentException("Invalid signing header");
  HttpRequest request =
      HttpRequest.newBuilder(URI.create(JWKS_URL)).timeout(Duration.ofSeconds(5)).GET().build();
  HttpResponse<InputStream> response =
      HTTP.send(request, HttpResponse.BodyHandlers.ofInputStream());
  byte[] body = readBody(response.body(), Duration.ofSeconds(5));
  if (response.statusCode() != 200) throw new IllegalStateException("Signing keys unavailable");
  JsonNode keys = JSON.readTree(body).path("keys");
  if (!keys.isArray()) throw new IllegalArgumentException("Invalid signing keys");
  RSAPublicKey selected = null;
  for (JsonNode key : keys) {
    if (!token.getKeyId().equals(key.path("kid").asText())) continue;
    if (selected != null
        || !"RSA".equals(key.path("kty").asText())
        || (key.has("alg") && !"RS256".equals(key.path("alg").asText()))
        || (key.has("use") && !"sig".equals(key.path("use").asText())))
      throw new IllegalArgumentException("Invalid signing key");
    BigInteger n = new BigInteger(1, Base64.getUrlDecoder().decode(key.path("n").asText()));
    BigInteger e = new BigInteger(1, Base64.getUrlDecoder().decode(key.path("e").asText()));
    if (n.bitLength() < 2048
        || e.compareTo(BigInteger.valueOf(3)) < 0
        || e.bitLength() > 31
        || !e.testBit(0)) throw new IllegalArgumentException("Invalid RSA key");
    selected =
        (RSAPublicKey) KeyFactory.getInstance("RSA").generatePublic(new RSAPublicKeySpec(n, e));
  }
  if (selected == null) throw new IllegalArgumentException("Unknown signing key");
  return selected;
}

private static final String LOGOUT_EVENT = "http://schemas.openid.net/event/backchannel-logout";

private static boolean nonempty(JsonNode value) {
  return value != null && value.isTextual() && !value.asText().isBlank();
}

public static DecodedJWT verifyLogoutToken(String rawToken) throws Exception {
  DecodedJWT untrusted = JWT.decode(rawToken);
  if (!"logout+jwt".equals(untrusted.getType()))
    throw new IllegalArgumentException("Invalid Logout Token type");
  DecodedJWT verified =
      JWT.require(Algorithm.RSA256(signingKey(untrusted), null))
          .withIssuer(ISSUER)
          .withAudience(CLIENT_ID)
          .withClaimPresence("exp")
          .withClaimPresence("iat")
          .acceptLeeway(5)
          .build()
          .verify(rawToken);
  JsonNode claims = JSON.readTree(Base64.getUrlDecoder().decode(verified.getPayload()));
  JsonNode issued = claims.path("iat"), expires = claims.path("exp");
  double now = Instant.now().getEpochSecond();
  double iat = issued.asDouble(), exp = expires.asDouble();
  JsonNode event = claims.path("events").path(LOGOUT_EVENT);
  if (!issued.isNumber()
      || !expires.isNumber()
      || !Double.isFinite(iat)
      || !Double.isFinite(exp)
      || iat < now - 125
      || iat > now + 5
      || exp <= iat
      || exp > iat + 120
      || exp <= now - 5
      || !nonempty(claims.get("jti"))
      || !event.isObject()
      || !event.isEmpty()
      || claims.has("nonce")
      || (!claims.has("sub") && !claims.has("sid"))
      || (claims.has("sub") && !nonempty(claims.get("sub")))
      || (claims.has("sid") && !nonempty(claims.get("sid")))
      || (claims.has("nbf")
          && (!claims.get("nbf").isNumber()
              || !Double.isFinite(claims.get("nbf").asDouble())
              || claims.get("nbf").asDouble() > now + 5)))
    throw new IllegalArgumentException("Invalid Logout Token claims");
  // The receiver must atomically reject repeated jti values until exp plus clock tolerance
  // and invalidate matching application sessions using this verified sub/sid.
  return verified;
}
```

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Text.Json;
using Microsoft.IdentityModel.Tokens;

static async Task<JwtSecurityToken> VerifyLogoutTokenAsync(string rawToken)
{
    const string issuer = "https://auth.openai.com";
    const string clientId = "oaiapp_example"; // Replace with your approved registration.
    const string logoutEvent = "http://schemas.openid.net/event/backchannel-logout";
    JwtSecurityTokenHandler validator = new() { MapInboundClaims = false, MaximumTokenSizeInBytes = 65536 };
    JwtSecurityToken untrusted = validator.ReadJwtToken(rawToken);
    if (untrusted.Header.Typ != "logout+jwt" || untrusted.Header.Alg != SecurityAlgorithms.RsaSha256 ||
        string.IsNullOrWhiteSpace(untrusted.Header.Kid))
        throw new SecurityTokenException("Invalid Logout Token header.");

    // Trust only the fixed issuer's JWKS, never a key URL supplied by the token.
    using CancellationTokenSource deadline = new(TimeSpan.FromSeconds(5));
    using HttpClientHandler handler = new() { AllowAutoRedirect = false };
    using HttpClient http = new(handler);
    using HttpResponseMessage response = await http.GetAsync("https://auth.openai.com/.well-known/jwks.json",
        HttpCompletionOption.ResponseHeadersRead, deadline.Token);
    if (!response.IsSuccessStatusCode) throw new HttpRequestException("Could not retrieve the issuer's signing keys.");
    await response.Content.LoadIntoBufferAsync(1_048_576, deadline.Token);
    string json = await response.Content.ReadAsStringAsync(deadline.Token);
    JsonWebKey[] keys = new JsonWebKeySet(json).Keys.Where(key => key.Kid == untrusted.Header.Kid).ToArray();
    if (keys.Length != 1 || keys[0].Kty != "RSA" || keys[0].KeySize < 2048 ||
        (!string.IsNullOrEmpty(keys[0].Use) && keys[0].Use != "sig") ||
        (!string.IsNullOrEmpty(keys[0].Alg) && keys[0].Alg != SecurityAlgorithms.RsaSha256) ||
        (keys[0].KeyOps.Count > 0 && !keys[0].KeyOps.Contains("verify")))
        throw new SecurityTokenException("Unknown or invalid signing key.");
    validator.ValidateToken(rawToken, new TokenValidationParameters
    {
        ValidIssuer = issuer,
        ValidAudience = clientId,
        IssuerSigningKey = keys[0],
        ValidAlgorithms = [SecurityAlgorithms.RsaSha256],
        ValidTypes = ["logout+jwt"],
        RequireSignedTokens = true,
        RequireExpirationTime = true,
        ValidateIssuerSigningKey = true,
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ClockSkew = TimeSpan.FromSeconds(5)
    }, out SecurityToken validated);
    JwtSecurityToken token = (JwtSecurityToken)validated;
    long now = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
    using JsonDocument payload = JsonDocument.Parse(token.Payload.SerializeToJson());
    bool validEvent = payload.RootElement.TryGetProperty("events", out JsonElement events) &&
        events.ValueKind == JsonValueKind.Object && events.TryGetProperty(logoutEvent, out JsonElement value) &&
        value.ValueKind == JsonValueKind.Object && !value.EnumerateObject().Any();
    bool hasSubject = token.Payload.ContainsKey("sub"), hasSession = token.Payload.ContainsKey("sid");
    if (!payload.RootElement.TryGetProperty("iat", out JsonElement iat) || !iat.TryGetInt64(out long issued) ||
        !payload.RootElement.TryGetProperty("exp", out JsonElement exp) || !exp.TryGetInt64(out long expires) ||
        issued < now - 125 || issued > now + 5 || expires <= issued || expires > issued + 120 ||
        !payload.RootElement.TryGetProperty("jti", out JsonElement tokenId) ||
        tokenId.ValueKind != JsonValueKind.String || string.IsNullOrWhiteSpace(tokenId.GetString()) ||
        !validEvent || token.Payload.ContainsKey("nonce") ||
        !(hasSubject || hasSession) || (hasSubject && (payload.RootElement.GetProperty("sub").ValueKind != JsonValueKind.String ||
            string.IsNullOrWhiteSpace(payload.RootElement.GetProperty("sub").GetString()))) ||
        (hasSession && string.IsNullOrWhiteSpace(token.Payload["sid"] as string)))
        throw new SecurityTokenException("Invalid Logout Token claims.");

    // The receiver must atomically reject reused jti values until exp + 5 and
    // revoke sessions matching this verified issuer/client and sub/sid.
    return token;
}

string rawToken = Environment.GetEnvironmentVariable("OPENAI_LOGOUT_TOKEN")
    ?? throw new InvalidOperationException("Provide a fresh Logout Token.");
await VerifyLogoutTokenAsync(rawToken);
Console.WriteLine("Logout Token verified");
```

```ruby
require "json"
require "jwt"
require "net/http"
require "timeout"
require "uri"

class ChatGPTBackchannelLogout
  ISSUER = "https://auth.openai.com"
  CLIENT_ID = "oaiapp_example" # Replace with your registered client ID.
  LOGOUT_EVENT = "http://schemas.openid.net/event/backchannel-logout"

  def verify_logout_token(raw_token)
    raise ArgumentError, "Token is too large" if raw_token.bytesize > 65_536

    _untrusted, header = JWT.decode(raw_token, nil, false, {})
    raise ArgumentError, "Invalid Logout Token type" unless header["typ"] == "logout+jwt"

    claims, = JWT.decode(
      raw_token, signing_key(raw_token), true,
      algorithms: ["RS256"], iss: ISSUER, verify_iss: true,
      aud: CLIENT_ID, verify_aud: true,
      required_claims: ["iss", "aud", "iat", "exp", "jti", "events"],
      verify_expiration: false, verify_not_before: false, verify_iat: false
    )
    now = Time.now.to_f
    issued = claims["iat"]
    expires = claims["exp"]
    not_before = claims.fetch("nbf", now)
    valid = numeric_date?(issued) && numeric_date?(expires) &&
            issued >= now - 125 && issued <= now + 5 &&
            expires > issued && expires <= issued + 120 && expires > now - 5 &&
            numeric_date?(not_before) && not_before <= now + 5 &&
            nonempty?(claims["jti"]) && claims["events"].is_a?(Hash) &&
            claims["events"][LOGOUT_EVENT] == {} && !claims.key?("nonce") &&
            (claims.key?("sub") || claims.key?("sid")) &&
            (!claims.key?("sub") || nonempty?(claims["sub"])) &&
            (!claims.key?("sid") || nonempty?(claims["sid"]))
    unless valid
      raise ArgumentError, "Invalid Logout Token claims"
    end

    # The receiver must atomically reject reused jti values until exp + 5 and
    # invalidate sessions matching this verified issuer/client and sub/sid.
    claims
  end

  private

  def nonempty?(value)
    value.is_a?(String) && !value.strip.empty?
  end

  # Bound the entire exchange, including a slowly delivered body. Net::HTTP does
  # not follow redirects; only the fixed issuer endpoints below are requested.
  def request_json(uri, request, seconds)
    Timeout.timeout(seconds) do
      Net::HTTP.start(
        uri.host, uri.port, use_ssl: true,
        open_timeout: seconds, read_timeout: seconds, write_timeout: seconds
      ) do |http|
        http.max_retries = 0
        http.request(request) do |response|
          body = +""
          response.read_body do |chunk|
            raise "OAuth response is too large" if body.bytesize + chunk.bytesize > 1_048_576

            body << chunk
          end
          unless response.is_a?(Net::HTTPSuccess)
            warn "OpenAI OAuth request failed: status=#{response.code} request_id=#{response["x-request-id"]}"
            raise "OpenAI OAuth request failed"
          end
          return JSON.parse(body)
        end
      end
    end
  end

  def signing_key(raw_token)
    raise ArgumentError, "Token is too large" if raw_token.bytesize > 65_536

    _claims, header = JWT.decode(raw_token, nil, false, {})
    unless header["alg"] == "RS256" && nonempty?(header["kid"])
      raise ArgumentError, "Invalid signing header"
    end

    uri = URI("https://auth.openai.com/.well-known/jwks.json")
    document = request_json(uri, Net::HTTP::Get.new(uri), 5)
    keys = document.fetch("keys").select { |key| key["kid"] == header["kid"] }
    raise ArgumentError, "Unknown or ambiguous signing key" unless keys.length == 1

    key = keys.first
    valid = key["kty"] == "RSA" && (!key.key?("alg") || key["alg"] == "RS256") &&
            (!key.key?("use") || key["use"] == "sig") &&
            (!key.key?("key_ops") || key["key_ops"].include?("verify"))
    unless valid
      raise ArgumentError, "Invalid signing key"
    end

    public_key = JWT::JWK.import(key).public_key
    raise ArgumentError, "RSA key is too small" if public_key.n.num_bits < 2048

    public_key
  end

  def numeric_date?(value)
    value.is_a?(Integer) || (value.is_a?(Float) && value.finite?)
  end
end
```





The Go example uses `github.com/golang-jwt/jwt/v5`. Treat `errSigningKeys` as a temporary server failure. For invalid tokens, reject the request without revoking sessions, and keep verifier diagnostics out of responses.







The Java example uses Jackson and Auth0 `java-jwt`. Pass the received token in `OPENAI_LOGOUT_TOKEN`. The command verifies the token; your endpoint must reject replayed token IDs and revoke the matching application sessions. Keep verifier diagnostics out of HTTP responses.







The C# example uses .NET 10 and `System.IdentityModel.Tokens.Jwt`. Pass the received token in `OPENAI_LOGOUT_TOKEN`. The command verifies the token; your endpoint must reject replayed token IDs and revoke matching application sessions. Keep verifier diagnostics out of HTTP responses.







The Ruby example uses the `jwt` gem and `Net::HTTP`. Pass the received token in `OPENAI_LOGOUT_TOKEN`. The command verifies the token; your endpoint must reject replayed token IDs and revoke matching application sessions. Keep verifier diagnostics out of HTTP responses.




After validation, use the returned claims to select and revoke sessions. In your
endpoint, parse the form body, handle duplicate requests, and return HTTP
responses.




In Python, catch
`jwt.InvalidTokenError` for invalid tokens. An unknown signing key can raise
`jwt.PyJWKClientError`; distinguish an unknown key in a successfully fetched key
set from a failure to fetch keys or a storage failure. Treat both failures as
server errors.







In TypeScript, reject tokens that fail validation without revoking sessions. Handle JWKS fetch failures as temporary server failures and distinguish them from an invalid token or an unknown signing key. Do not return verifier diagnostics or tokens to callers.




</details>

### Return a response

Return an HTTP status code to indicate the outcome of processing the notification.

| Status         | When to return it                                                                    |
| -------------- | ------------------------------------------------------------------------------------ |
| `200` or `204` | Logout is complete, the token was already processed, or no matching sessions remain. |
| `400`          | The token is invalid. Leave sessions unchanged.                                      |
| `503`          | A temporary server failure prevents validation or logout.                            |

## 3. Configure your endpoint

Configure your endpoint in OpenAI Platform to receive account security notifications.

1. In [OpenAI Platform](https://platform.openai.com/), select **OAuth apps** in the sidebar, select your client, and open **Security notifications**.
2. Select **Add logout endpoint** and enter your endpoint URL.
3. Select **Save endpoint**.
4. Select **Enable automatic logout** and confirm the action.
5. Check that **Automatic logout** shows **On** and the saved endpoint URL is correct.

If either change requires review, submit it and publish it after approval before
continuing. Existing settings stay active until publication. Saving the endpoint
alone doesn't enable production notifications.

If **Security notifications** is unavailable, contact OpenAI about access.

## 4. Test your integration

Use **Test endpoint** to send a signed Logout Token to your saved endpoint. The
test checks delivery; it doesn't verify that your app logs users out or enable
production notifications.

1. In **Security notifications**, select **Test endpoint**.
2. Enter any `sub` value in **Test user ID** and select **Send test**.
3. Confirm your endpoint returns `200` or `204`.

Test notifications automatically add `test-` to the `sub` value. For example,
`user-123` becomes `test-user-123`. To test logout for an existing user, validate
the Logout Token, then remove the leading `test-` from the received `sub` before
looking up the user and ending their sessions. Only remove this prefix when
processing test notifications.