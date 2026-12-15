# On your website

> For the complete documentation index, see [llms.txt](/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Sign in with ChatGPT is currently available to selected commercial partners
  through a limited trial. To join the waitlist, contact your OpenAI
  representative.

Add **Continue with ChatGPT** to your website using the OAuth 2.0 Authorization
Code flow with PKCE and OpenID Connect. Your backend exchanges the authorization
code, verifies the OpenAI ID token, associates the verified issuer, client ID, and
subject (`sub`) with an application account, and creates its own session.



> Illustration: A partner website sign-in modal titled Sign in to Acme. A work email field and Sign in with email button appear above a separate Sign in with ChatGPT button with the ChatGPT logo and an account avatar. Terms and Privacy Policy appear at the bottom of the modal.



The recommended labels are **Continue with ChatGPT** and **Sign in with ChatGPT**.
If your other sign-in options use an icon with a short label, you can use the
ChatGPT logo with **ChatGPT** as the label. Choose a style that fits your sign-in
page.

The following examples show the full-length labels in black and white.



> Illustration: Four ChatGPT sign-in button formats: Continue with ChatGPT on black or white, and Sign in with ChatGPT on black or white. Each button includes the ChatGPT logo.



## Before you begin

[Request an OAuth client](https://developers.openai.com/siwc/request-client-id). You need:

- An OpenAI client ID, typically beginning with `oaiapp_`.
- An exact registered callback URL for each environment.
- The OpenAI issuer and corresponding authorization, token, and JWKS endpoints.
- Your registered token-endpoint authentication method and, for a confidential client, its client secret.
- A backend that can hold short-lived transaction state and create secure application sessions.

OpenAI publishes its production OpenID Connect discovery document at
`https://auth.openai.com/.well-known/openid-configuration`. Load the `issuer`,
`authorization_endpoint`, `token_endpoint`, and `jwks_uri` values from that
document. The production configuration in this example is:

```text
Issuer: https://auth.openai.com
Authorization endpoint: https://auth.openai.com/api/accounts/authorize
Token endpoint: https://auth.openai.com/api/accounts/oauth/token
JWKS URI: https://auth.openai.com/.well-known/jwks.json
Client ID: oaiapp_example
Redirect URI: https://example.com/auth/openai/callback
```

Replace the illustrative client ID and redirect URI with the values supplied for
your application. Require the ID token's `iss` claim to exactly match the issuer
returned by discovery.

OpenAI supports both public and confidential clients. For a confidential client,
store `OPENAI_CLIENT_SECRET` in your server-side secret manager. Public clients
don't receive or use a client secret. This guide covers
identity scopes; [ChatGPT plan usage in open-source apps](https://developers.openai.com/siwc/token-sharing-open-source/sign-in)
has a separate authorization and registration flow.

Use a maintained OAuth or OpenID Connect library when possible. The examples
  below show backend operations using Node's `crypto` module and `jose`, or
  Python's `secrets` and `hashlib` modules, HTTPX, and PyJWT. The Go examples
  use the standard library's HTTP and cryptography packages and
  `github.com/golang-jwt/jwt/v5`. The Java examples use
  `java.net.http.HttpClient`, Jackson, and Auth0 `java-jwt`. The Ruby examples
  use `Net::HTTP`, standard cryptography libraries, and the `jwt` gem. The C#
  examples use .NET 10, `HttpClient`, and `System.IdentityModel.Tokens.Jwt`.
  Wire them to your application routes and session store. The Python session
  function returns an HTTPX response; send its status and headers through your
  web framework's response API. The Ruby session function returns a
  Rack-compatible status, headers, and body tuple. The samples use in-memory
  stores; production storage must expire transactions and support atomic,
  one-time consumption across instances.




The C# excerpts form one `WebsiteApplication` class. Combine them in order, then create one instance for your application routes. The session method returns a cookie header; send it as `Set-Cookie` when redirecting to `/app`. Implement session lookup and revocation in your application's session store.







The Ruby excerpts form one `ChatGPTWebsiteSignIn` class. Combine them in order: the final excerpt closes the class and creates `application`. Have your routes call methods on that instance.




## 1. Add the sign-in button

Point the button to your application's sign-in route. In this example, implement
`/auth/openai` on your backend to create a sign-in transaction and redirect the
browser to OpenAI's authorization endpoint. The following steps show how to
generate PKCE values and exchange tokens on the backend.

```html
<a
  href="/auth/openai"
  data-oai-siwc-button
  data-oai-siwc-button-client="oaiapp_example"
>
  Continue with ChatGPT
</a>
```

Add the `data-oai-siwc-button` HTML attribute to each Sign in with ChatGPT
  button or link on your page to help OpenAI verify your integration and
  troubleshoot sign-in issues. Add the attribute directly to the clickable
  element without a value. Optionally set `data-oai-siwc-button-client` to the
  OAuth client ID used by that button or link.

Keep the button discoverable for new and returning users. Use approved OpenAI
branding and assets, with a clear, accessible label such as **Continue with
ChatGPT**.

## 2. Create a one-time sign-in transaction

Generate a fresh `state`, PKCE verifier, S256 challenge, and nonce on your backend.
Bind the transaction to a server-generated browser session identifier.

The recommended timeout for the sign-in transaction is at least 10 minutes.
Some users need that long to complete steps such as email verification and
return to your app. If the transaction expires before your app receives the
callback, the user must start over.

Include the following optional query parameters on the initial OpenAI
authorization URL to help troubleshoot sign-in issues. Use opaque IDs that you
can match to your application's logs. These IDs do not expose the underlying
session or device data to OpenAI.

Store these values with the sign-in transaction so you can add them to the
authorization URL in the next step. The TypeScript example passes `deviceToken`,
`loginSessionId`, and `loginStartedAtMs` in the `signInMetadata` object. The Python
example stores the corresponding `ext_` parameter names in `sign_in_metadata`.
The Go example stores those names in the transaction’s `Metadata` values.

```typescript
import type { JWTPayload } from "jose";

type SignInMetadata = {
  deviceToken?: string;
  loginSessionId?: string;
  loginStartedAtMs?: number;
};
type SignInTransaction = {
  state: string;
  codeVerifier: string;
  codeChallenge: string;
  nonce: string;
  signInMetadata: SignInMetadata;
  redirectUri: string;
  expiresAt: number;
};

export function createSignInTransaction(
  browserSessionId: string,
  signInMetadata: SignInMetadata = {}
) {
  const state = randomValue();
  const codeVerifier = randomValue(64);
  const codeChallenge = crypto
    .createHash("sha256")
    .update(codeVerifier)
    .digest("base64url");
  const nonce = randomValue();
  const transaction = {
    state,
    codeVerifier,
    codeChallenge,
    nonce,
    signInMetadata,
    redirectUri,
    expiresAt: Date.now() + 10 * 60 * 1000,
  };

  transactions.set(browserSessionId, transaction);
  return transaction;
}

export function startSignIn(
  browserSessionId: string,
  deviceToken: string,
  loginSessionId: string
) {
  return createSignInTransaction(browserSessionId, {
    deviceToken,
    loginSessionId,
    loginStartedAtMs: Date.now(),
  });
}
```

```python
import base64
import hashlib
import json
import logging
import os
import secrets
import time
from dataclasses import dataclass, field
from urllib.parse import parse_qs, quote_plus, urlencode, urlsplit

import httpx
import jwt

CLIENT_ID = "oaiapp_example"
REDIRECT_URI = "https://example.com/auth/openai/callback"
ISSUER = "https://auth.openai.com"
AUTHORIZATION_ENDPOINT = "https://auth.openai.com/api/accounts/authorize"
TOKEN_ENDPOINT = "https://auth.openai.com/api/accounts/oauth/token"
jwks = jwt.PyJWKClient("https://auth.openai.com/.well-known/jwks.json", timeout=5)


@dataclass
class SignInTransaction:
    state: str
    code_verifier: str
    code_challenge: str
    nonce: str
    redirect_uri: str
    expires_at: float
    sign_in_metadata: dict = field(default_factory=dict)


def create_sign_in_transaction(browser_session_id, sign_in_metadata=None):
    verifier = secrets.token_urlsafe(64)
    challenge = (
        base64.urlsafe_b64encode(hashlib.sha256(verifier.encode("ascii")).digest())
        .rstrip(b"=")
        .decode("ascii")
    )
    transaction = SignInTransaction(
        state=secrets.token_urlsafe(32),
        code_verifier=verifier,
        code_challenge=challenge,
        nonce=secrets.token_urlsafe(32),
        redirect_uri=REDIRECT_URI,
        expires_at=time.time() + 600,
        sign_in_metadata=dict(sign_in_metadata or {}),
    )
    transactions[browser_session_id] = transaction
    return transaction


def start_sign_in(browser_session_id, device_token, login_session_id):
    return create_sign_in_transaction(
        browser_session_id,
        {
            "ext_device_token": device_token,
            "ext_login_session_id": login_session_id,
            "ext_login_started_at_ms": int(time.time() * 1000),
        },
    )


transactions: dict[str, SignInTransaction] = {}
accounts = {}
sessions = {}
```

```go
import (
	"context"
	"crypto/rand"
	"crypto/rsa"
	"crypto/sha256"
	"crypto/subtle"
	"encoding/base64"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"log"
	"math/big"
	"net/http"
	"net/url"
	"os"
	"strconv"
	"strings"
	"sync"
	"time"

	"github.com/golang-jwt/jwt/v5"
)

const clientID = "oaiapp_example"
const redirectURI = "https://example.com/auth/openai/callback"
const issuer = "https://auth.openai.com"
const authorizationEndpoint = "https://auth.openai.com/api/accounts/authorize"
const tokenEndpoint = "https://auth.openai.com/api/accounts/oauth/token"
const jwksURL = "https://auth.openai.com/.well-known/jwks.json"

var httpClient = &http.Client{
	Timeout:       15 * time.Second,
	CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse },
}

type signInTransaction struct {
	State, CodeVerifier, CodeChallenge, Nonce, RedirectURI string
	ExpiresAt                                              time.Time
	Metadata                                               url.Values
}

// One process owns these stores. Use shared, expiring storage with atomic
// consumption across production workers. Bind the key to a secure pre-login session.
var store = struct {
	sync.Mutex
	transactions map[string]signInTransaction
	accounts     map[[3]string]string
	sessions     map[string]applicationSession
}{transactions: make(map[string]signInTransaction), accounts: make(map[[3]string]string), sessions: make(map[string]applicationSession)}

func randomValue() (string, error) {
	var value [32]byte
	if _, err := rand.Read(value[:]); err != nil {
		return "", err
	}
	return base64.RawURLEncoding.EncodeToString(value[:]), nil
}

func createSignInTransaction(browserSessionID string, metadata url.Values) (signInTransaction, error) {
	if strings.TrimSpace(browserSessionID) == "" {
		return signInTransaction{}, errors.New("missing browser session")
	}
	verifier, err := randomValue()
	if err != nil {
		return signInTransaction{}, err
	}
	state, err := randomValue()
	if err != nil {
		return signInTransaction{}, err
	}
	nonce, err := randomValue()
	if err != nil {
		return signInTransaction{}, err
	}
	digest := sha256.Sum256([]byte(verifier))
	transaction := signInTransaction{State: state, CodeVerifier: verifier, CodeChallenge: base64.RawURLEncoding.EncodeToString(digest[:]), Nonce: nonce, RedirectURI: redirectURI, ExpiresAt: time.Now().Add(10 * time.Minute), Metadata: metadata}
	store.Lock()
	defer store.Unlock()
	for id, pending := range store.transactions {
		if !pending.ExpiresAt.After(time.Now()) {
			delete(store.transactions, id)
		}
	}
	if len(store.transactions) >= 1024 {
		return signInTransaction{}, errors.New("too many pending sign-ins")
	}
	store.transactions[browserSessionID] = transaction
	return transaction, nil
}

func startSignIn(browserSessionID, deviceToken, loginSessionID string) (signInTransaction, error) {
	return createSignInTransaction(browserSessionID, url.Values{
		"ext_device_token": {deviceToken}, "ext_login_session_id": {loginSessionID},
		"ext_login_started_at_ms": {strconv.FormatInt(time.Now().UnixMilli(), 10)},
	})
}
```

```java
import com.auth0.jwt.JWT;
import com.auth0.jwt.algorithms.Algorithm;
import com.auth0.jwt.interfaces.DecodedJWT;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.sun.net.httpserver.HttpExchange;
import java.io.InputStream;
import java.math.BigInteger;
import java.net.URI;
import java.net.URLDecoder;
import java.net.URLEncoder;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.charset.StandardCharsets;
import java.security.KeyFactory;
import java.security.MessageDigest;
import java.security.SecureRandom;
import java.security.interfaces.RSAPublicKey;
import java.security.spec.RSAPublicKeySpec;
import java.time.Duration;
import java.time.Instant;
import java.util.Base64;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

private static final String REDIRECT_URI = "https://example.com/auth/openai/callback";
private static final String AUTHORIZE_URL = "https://auth.openai.com/api/accounts/authorize";
private static final String TOKEN_URL = "https://auth.openai.com/api/accounts/oauth/token";
private static final SecureRandom RANDOM = new SecureRandom();
// Single-process demonstration. Production workers need shared expiring storage and atomic take.
// Obtain the browser session ID from a secure pre-login session, not a callback parameter.
private static final Map<String, Transaction> TRANSACTIONS = new HashMap<>();
private static final Map<IdentityKey, String> ACCOUNTS = new HashMap<>();
private static final Map<String, Session> SESSIONS = new HashMap<>();

public record Transaction(
    String state,
    String verifier,
    String challenge,
    String nonce,
    String redirectUri,
    Instant expiresAt,
    Map<String, String> metadata) {}

private static String randomValue() {
  byte[] bytes = new byte[32];
  RANDOM.nextBytes(bytes);
  return Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
}

public static synchronized Transaction startSignIn(
    String browserSessionId, String deviceToken, String loginSessionId) throws Exception {
  if (browserSessionId == null || browserSessionId.isBlank())
    throw new IllegalArgumentException("Missing browser session");
  TRANSACTIONS.values().removeIf(t -> !t.expiresAt().isAfter(Instant.now()));
  if (TRANSACTIONS.size() >= 1024) throw new IllegalStateException("Too many pending sign-ins");
  String verifier = randomValue();
  String challenge =
      Base64.getUrlEncoder()
          .withoutPadding()
          .encodeToString(
              MessageDigest.getInstance("SHA-256")
                  .digest(verifier.getBytes(StandardCharsets.US_ASCII)));
  Map<String, String> metadata = new HashMap<>();
  if (deviceToken != null && !deviceToken.isBlank())
    metadata.put("ext_device_token", deviceToken);
  if (loginSessionId != null && !loginSessionId.isBlank())
    metadata.put("ext_login_session_id", loginSessionId);
  metadata.put("ext_login_started_at_ms", Long.toString(System.currentTimeMillis()));
  Transaction transaction =
      new Transaction(
          randomValue(),
          verifier,
          challenge,
          randomValue(),
          REDIRECT_URI,
          Instant.now().plusSeconds(600),
          Map.copyOf(metadata));
  TRANSACTIONS.put(browserSessionId, transaction);
  return transaction;
}
```

```csharp
using System.Collections.Specialized;
using System.IdentityModel.Tokens.Jwt;
using System.Net.Http.Headers;
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;
using System.Web;
using Microsoft.IdentityModel.Tokens;

public sealed class WebsiteApplication
{
    // Replace these illustrative values with your approved registration.
    private const string ClientId = "oaiapp_example";
    private const string RedirectUri = "https://example.com/auth/openai/callback";
    private const string Issuer = "https://auth.openai.com";
    private readonly object gate = new();
    private readonly Dictionary<string, Transaction> transactions = new(StringComparer.Ordinal);
    private readonly Dictionary<string, string> accounts = new(StringComparer.Ordinal);
    private readonly Dictionary<string, Session> sessions = new(StringComparer.Ordinal);
    public sealed record Transaction(string State, string Verifier, string Challenge,
        string Nonce, DateTimeOffset ExpiresAt, string? DeviceToken,
        string? LoginSessionId, long LoginStartedAtMs);

    public Transaction StartSignIn(string browserSessionId, string? deviceToken, string? loginSessionId)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(browserSessionId);
        string verifier = Base64UrlEncoder.Encode(RandomNumberGenerator.GetBytes(64));
        Transaction transaction = new(RandomValue(), verifier,
            Base64UrlEncoder.Encode(SHA256.HashData(Encoding.ASCII.GetBytes(verifier))),
            RandomValue(), DateTimeOffset.UtcNow.AddMinutes(10), deviceToken,
            loginSessionId, DateTimeOffset.UtcNow.ToUnixTimeMilliseconds());
        lock (gate)
        {
            foreach (string key in transactions.Where(p => p.Value.ExpiresAt <= DateTimeOffset.UtcNow)
                .Select(p => p.Key).ToArray()) transactions.Remove(key);
            if (transactions.Count >= 1024) throw new InvalidOperationException("Too many pending sign-ins.");
            transactions[browserSessionId] = transaction;
        }
        return transaction;
    }
    private static string RandomValue() => Base64UrlEncoder.Encode(RandomNumberGenerator.GetBytes(32));
```

```ruby
require "base64"
require "digest"
require "json"
require "jwt"
require "net/http"
require "openssl"
require "securerandom"
require "timeout"
require "uri"

class ChatGPTWebsiteSignIn
  CLIENT_ID = "oaiapp_example"
  REDIRECT_URI = "https://example.com/auth/openai/callback"
  ISSUER = "https://auth.openai.com"
  TOKEN_ENDPOINT = URI("https://auth.openai.com/api/accounts/oauth/token")

  def initialize
    @transactions = {}
    @accounts = {}
    @sessions = {}
    @lock = Mutex.new
  end

  def create_sign_in_transaction(browser_session_id, sign_in_metadata = {})
    raise ArgumentError, "Missing browser session" unless nonempty?(browser_session_id)

    verifier = SecureRandom.urlsafe_base64(64, false)
    transaction = {
      state: SecureRandom.urlsafe_base64(32, false),
      code_verifier: verifier,
      code_challenge: Base64.urlsafe_encode64(Digest::SHA256.digest(verifier), padding: false),
      nonce: SecureRandom.urlsafe_base64(32, false),
      redirect_uri: REDIRECT_URI,
      expires_at: Time.now.to_f + 600,
      sign_in_metadata: sign_in_metadata.dup.freeze
    }.freeze
    @lock.synchronize do
      @transactions.delete_if { |_, value| value[:expires_at] <= Time.now.to_f }
      raise "Too many pending sign-ins" if @transactions.length >= 1024

      @transactions[browser_session_id] = transaction
    end
    transaction
  end

  def start_sign_in(browser_session_id, device_token, login_session_id)
    create_sign_in_transaction(
      browser_session_id,
      ext_device_token: device_token,
      ext_login_session_id: login_session_id,
      ext_login_started_at_ms: (Time.now.to_f * 1000).to_i
    )
  end
```


The example expires transactions after 10 minutes. Store the browser session
identifier in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie. Keep the verifier and
other transaction values server-side.

## 3. Redirect to OpenAI

Build the authorization URL on your backend, then redirect the browser to it.
Include the optional sign-in signals below to help troubleshoot sign-in issues.
They help you and OpenAI match an authorization request to your app's device
and login session logs and identify when the user started signing in. This makes
it easier to investigate a specific sign-in attempt together.

| Parameter                 | Type    | Description                                                                                                              |
| ------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------ |
| `ext_device_token`        | String  | An opaque identifier assigned by your app to the device. Reuse it for sign-in attempts from the same device.             |
| `ext_login_session_id`    | String  | An opaque identifier for the app's login session, used to match the sign-in request to your session logs.                |
| `ext_login_started_at_ms` | Integer | The Unix timestamp in milliseconds when the user starts signing in to your app. OpenAI ignores values that aren't valid. |

The example adds these parameters when the transaction contains their values.
Send them in the authorization request, not the token exchange.

```typescript
export function buildAuthorizationUrl(transaction: SignInTransaction) {
  const authorizationUrl = new URL(authorizationEndpoint);
  const params = new URLSearchParams({
    client_id: clientId,
    redirect_uri: transaction.redirectUri,
    response_type: "code",
    scope: "openid profile email",
    state: transaction.state,
    code_challenge: transaction.codeChallenge,
    code_challenge_method: "S256",
    nonce: transaction.nonce,
  });
  const { deviceToken, loginSessionId, loginStartedAtMs } =
    transaction.signInMetadata;
  if (deviceToken != null) params.set("ext_device_token", deviceToken);
  if (loginSessionId != null) {
    params.set("ext_login_session_id", loginSessionId);
  }
  if (loginStartedAtMs != null) {
    params.set("ext_login_started_at_ms", String(loginStartedAtMs));
  }
  authorizationUrl.search = params.toString();

  return authorizationUrl.toString();
}
```

```python
def build_authorization_url(transaction):
    params = {
        "client_id": CLIENT_ID,
        "redirect_uri": transaction.redirect_uri,
        "response_type": "code",
        "scope": "openid profile email",
        "state": transaction.state,
        "code_challenge": transaction.code_challenge,
        "code_challenge_method": "S256",
        "nonce": transaction.nonce,
    }
    for name in ("ext_device_token", "ext_login_session_id", "ext_login_started_at_ms"):
        value = transaction.sign_in_metadata.get(name)
        if value is not None:
            params[name] = str(value)
    return AUTHORIZATION_ENDPOINT + "?" + urlencode(params)
```

```go
func buildAuthorizationURL(transaction signInTransaction) string {
	params := url.Values{
		"client_id": {clientID}, "redirect_uri": {transaction.RedirectURI},
		"response_type": {"code"}, "scope": {"openid profile email"},
		"state": {transaction.State}, "nonce": {transaction.Nonce},
		"code_challenge": {transaction.CodeChallenge}, "code_challenge_method": {"S256"},
	}
	for _, name := range []string{"ext_device_token", "ext_login_session_id", "ext_login_started_at_ms"} {
		if value := transaction.Metadata.Get(name); value != "" {
			params.Set(name, value)
		}
	}
	return authorizationEndpoint + "?" + params.Encode()
}
```

```java
private static String encode(String value) {
  return URLEncoder.encode(value, StandardCharsets.UTF_8);
}

private static String form(Map<String, String> values) {
  return values.entrySet().stream()
      .map(e -> encode(e.getKey()) + "=" + encode(e.getValue()))
      .collect(java.util.stream.Collectors.joining("&"));
}

public static String buildAuthorizationUrl(Transaction transaction) {
  Map<String, String> params = new LinkedHashMap<>();
  params.put("client_id", CLIENT_ID);
  params.put("redirect_uri", transaction.redirectUri());
  params.put("response_type", "code");
  params.put("scope", "openid profile email");
  params.put("state", transaction.state());
  params.put("nonce", transaction.nonce());
  params.put("code_challenge", transaction.challenge());
  params.put("code_challenge_method", "S256");
  for (String name :
      new String[] {"ext_device_token", "ext_login_session_id", "ext_login_started_at_ms"}) {
    if (transaction.metadata().containsKey(name))
      params.put(name, transaction.metadata().get(name));
  }
  return AUTHORIZE_URL + "?" + form(params);
}
```

```csharp
public static Uri BuildAuthorizationUrl(Transaction transaction)
{
    NameValueCollection query = HttpUtility.ParseQueryString("");
    query["client_id"] = ClientId;
    query["redirect_uri"] = RedirectUri;
    query["response_type"] = "code";
    query["scope"] = "openid profile email";
    query["state"] = transaction.State;
    query["code_challenge"] = transaction.Challenge;
    query["code_challenge_method"] = "S256";
    query["nonce"] = transaction.Nonce;
    if (transaction.DeviceToken is not null) query["ext_device_token"] = transaction.DeviceToken;
    if (transaction.LoginSessionId is not null) query["ext_login_session_id"] = transaction.LoginSessionId;
    query["ext_login_started_at_ms"] = transaction.LoginStartedAtMs.ToString(System.Globalization.CultureInfo.InvariantCulture);
    return new Uri("https://auth.openai.com/api/accounts/authorize?" + query);
}
```

```ruby
def build_authorization_url(transaction)
  params = {
    client_id: CLIENT_ID,
    redirect_uri: transaction[:redirect_uri],
    response_type: "code",
    scope: "openid profile email",
    state: transaction[:state],
    code_challenge: transaction[:code_challenge],
    code_challenge_method: "S256",
    nonce: transaction[:nonce]
  }
  [:ext_device_token, :ext_login_session_id, :ext_login_started_at_ms].each do |name|
    value = transaction[:sign_in_metadata][name]
    params[name] = value.to_s unless value.nil?
  end
  "https://auth.openai.com/api/accounts/authorize?#{URI.encode_www_form(params)}"
end
```


These scopes apply to identity sign-in:

| Scope     | Permission                                                           |
| --------- | -------------------------------------------------------------------- |
| `openid`  | Request an OpenID Connect identity token.                            |
| `profile` | Receive available profile claims, such as a name or profile picture. |
| `email`   | Receive available email and email-verification claims.               |

## 4. Handle the callback and verify state

Recover and consume the original transaction. Verify its expiration and returned
`state`, and check authorization errors before processing a code. Pass the
callback URL from the current request and the session identifier from the
browser's secure cookie.

```typescript
export function consumeSignInTransaction(
  browserSessionId: string,
  callbackUrl: URL
) {
  const transaction = transactions.get(browserSessionId);
  transactions.delete(browserSessionId);

  const returnedState = callbackUrl.searchParams.get("state");
  if (
    !transaction ||
    transaction.expiresAt <= Date.now() ||
    returnedState !== transaction.state
  ) {
    throw new Error("Sign-in could not be verified.");
  }

  if (callbackUrl.searchParams.has("error")) {
    throw new Error("Sign-in could not be completed.");
  }

  const code = callbackUrl.searchParams.get("code");
  if (!code) {
    throw new Error("The callback did not contain an authorization code.");
  }

  return { code, transaction };
}
```

```python
def single_parameter(params, name):
    values = params.get(name, [])
    if len(values) != 1 or not values[0]:
        raise ValueError(f"Expected one nonempty {name} parameter")
    return values[0]


def consume_sign_in_transaction(browser_session_id, callback_url):
    transaction = transactions.pop(browser_session_id, None)
    params = parse_qs(urlsplit(callback_url).query, keep_blank_values=True)
    returned_state = single_parameter(params, "state")
    if (
        transaction is None
        or transaction.expires_at <= time.time()
        or not secrets.compare_digest(
            returned_state.encode(), transaction.state.encode()
        )
    ):
        raise ValueError("Sign-in could not be verified")
    if "error" in params:
        raise ValueError("Sign-in could not be completed")
    return single_parameter(params, "code"), transaction
```

```go
func singleParameter(params url.Values, name string) (string, error) {
	values := params[name]
	if len(values) != 1 || values[0] == "" {
		return "", errors.New("missing or duplicate callback parameter")
	}
	return values[0], nil
}

func consumeSignInTransaction(browserSessionID, callbackURL string) (string, signInTransaction, error) {
	store.Lock()
	transaction, exists := store.transactions[browserSessionID]
	delete(store.transactions, browserSessionID)
	store.Unlock()
	invalid := errors.New("sign-in could not be verified")
	callback, err := url.Parse(callbackURL)
	if err != nil || !exists || !transaction.ExpiresAt.After(time.Now()) {
		return "", transaction, invalid
	}
	expected, _ := url.Parse(transaction.RedirectURI)
	if callback.Scheme != expected.Scheme || callback.Host != expected.Host || callback.Path != expected.Path || callback.User != nil || callback.Fragment != "" {
		return "", transaction, invalid
	}
	params, err := url.ParseQuery(callback.RawQuery)
	if err != nil {
		return "", transaction, invalid
	}
	state, err := singleParameter(params, "state")
	if err != nil || subtle.ConstantTimeCompare([]byte(state), []byte(transaction.State)) != 1 {
		return "", transaction, invalid
	}
	if params.Has("error") {
		return "", transaction, errors.New("sign-in could not be completed")
	}
	code, err := singleParameter(params, "code")
	return code, transaction, err
}
```

```java
public record Callback(String code, Transaction transaction) {}

private static boolean equal(String a, String b) {
  return a != null
      && b != null
      && MessageDigest.isEqual(
          a.getBytes(StandardCharsets.UTF_8), b.getBytes(StandardCharsets.UTF_8));
}

public static synchronized Callback consumeCallback(String browserSessionId, URI callback) {
  Transaction transaction = TRANSACTIONS.remove(browserSessionId);
  if (transaction == null || !transaction.expiresAt().isAfter(Instant.now()))
    throw new IllegalArgumentException("Missing or expired sign-in");
  URI expected = URI.create(transaction.redirectUri());
  if (!Objects.equals(callback.getScheme(), expected.getScheme())
      || !Objects.equals(callback.getRawAuthority(), expected.getRawAuthority())
      || !Objects.equals(callback.getRawPath(), expected.getRawPath())
      || callback.getUserInfo() != null
      || callback.getFragment() != null
      || callback.getRawQuery() == null)
    throw new IllegalArgumentException("Invalid callback location");
  Map<String, String> params = new HashMap<>();
  for (String pair : callback.getRawQuery().split("&")) {
    String[] parts = pair.split("=", 2);
    String name = URLDecoder.decode(parts[0], StandardCharsets.UTF_8);
    String value = parts.length == 2 ? URLDecoder.decode(parts[1], StandardCharsets.UTF_8) : "";
    if (params.putIfAbsent(name, value) != null)
      throw new IllegalArgumentException("Duplicate callback parameter");
  }
  if (!equal(params.get("state"), transaction.state()))
    throw new IllegalArgumentException("Invalid state");
  if (params.containsKey("error"))
    throw new IllegalArgumentException("Sign-in could not be completed");
  String code = params.get("code");
  if (code == null || code.isBlank())
    throw new IllegalArgumentException("Missing authorization code");
  return new Callback(code, transaction);
}
```

```csharp
public (string Code, Transaction Transaction) ConsumeCallback(string browserSessionId, Uri callback)
{
    Transaction? transaction;
    lock (gate) transactions.Remove(browserSessionId, out transaction);
    if (callback.OriginalString.Length > 16384 ||
        callback.GetLeftPart(UriPartial.Path) != RedirectUri ||
        callback.UserInfo.Length != 0 || callback.Fragment.Length != 0)
        throw new ArgumentException("Invalid callback URL.");
    NameValueCollection query = HttpUtility.ParseQueryString(callback.Query);
    if (query.AllKeys.Any(key => key is null || query.GetValues(key)?.Length != 1))
        throw new ArgumentException("Duplicate callback parameters.");
    string? Read(string name) => query.AllKeys.Contains(name, StringComparer.Ordinal) ? query[name] : null;
    if (transaction is null || transaction.ExpiresAt <= DateTimeOffset.UtcNow ||
        !SecureEquals(Read("state"), transaction.State))
        throw new ArgumentException("Sign-in could not be verified.");
    string? code = Read("code");
    if (Read("error") is not null || string.IsNullOrWhiteSpace(code))
        throw new ArgumentException("Sign-in could not be completed.");
    return (code, transaction);
}
private static bool SecureEquals(string? actual, string expected) => actual is not null &&
    CryptographicOperations.FixedTimeEquals(Encoding.UTF8.GetBytes(actual), Encoding.UTF8.GetBytes(expected));
```

```ruby
def consume_sign_in_transaction(browser_session_id, callback_url)
  transaction = @lock.synchronize { @transactions.delete(browser_session_id) }
  callback = URI(callback_url)
  expected = URI(REDIRECT_URI)
  pairs = URI.decode_www_form(callback.query.to_s)
  raise ArgumentError, "Duplicate callback parameters" unless pairs.map(&:first).uniq.length == pairs.length

  params = pairs.to_h
  state = params["state"]
  unless callback.scheme == expected.scheme && callback.host == expected.host &&
         callback.port == expected.port && callback.path == expected.path &&
         callback.userinfo.nil? && callback.fragment.nil? && transaction &&
         transaction[:expires_at] > Time.now.to_f && state.is_a?(String) && !state.empty? &&
         state.bytesize == transaction[:state].bytesize &&
         OpenSSL.fixed_length_secure_compare(state, transaction[:state])
    raise ArgumentError, "Sign-in could not be verified"
  end
  if params.key?("error") || !nonempty?(params["code"])
    raise ArgumentError, "Sign-in could not be completed"
  end

  [params["code"], transaction]
end
```


A missing, expired, reused, or mismatched transaction ends sign-in. Never redeem a
code from an unverified callback. Clear temporary browser state on success and
failure, and show an actionable sign-in error without exposing credentials.

## 5. Exchange the authorization code

Call the OpenAI token endpoint from your backend using the original redirect URI
and PKCE verifier. Use the token-endpoint authentication method provisioned for
your client.

### Public client

An identity-only public client requests `openid`, `profile`, and `email`. It
authenticates at the token endpoint with `none` and doesn't send a client secret.

```typescript
export async function exchangePublicClientCode(
  code: string,
  transaction: SignInTransaction
) {
  const body = new URLSearchParams({
    grant_type: "authorization_code",
    code,
    redirect_uri: transaction.redirectUri,
    client_id: clientId,
    code_verifier: transaction.codeVerifier,
  });

  return fetch(tokenEndpoint, {
    method: "POST",
    headers: {
      accept: "application/json",
      "content-type": "application/x-www-form-urlencoded",
    },
    body,
  });
}
```

```python
def exchange_public_client_code(code, transaction):
    return httpx.post(
        TOKEN_ENDPOINT,
        headers={"accept": "application/json"},
        data={
            "grant_type": "authorization_code",
            "code": code,
            "redirect_uri": transaction.redirect_uri,
            "client_id": CLIENT_ID,
            "code_verifier": transaction.code_verifier,
        },
        timeout=15,
        follow_redirects=False,
    )
```

```go
func tokenRequest(ctx context.Context, code string, transaction signInTransaction) (*http.Request, error) {
	params := url.Values{"grant_type": {"authorization_code"}, "code": {code}, "redirect_uri": {transaction.RedirectURI}, "client_id": {clientID}, "code_verifier": {transaction.CodeVerifier}}
	request, err := http.NewRequestWithContext(ctx, http.MethodPost, tokenEndpoint, strings.NewReader(params.Encode()))
	if err != nil {
		return nil, err
	}
	request.Header.Set("Content-Type", "application/x-www-form-urlencoded")
	request.Header.Set("Accept", "application/json")
	return request, nil
}

func exchangePublicClientCode(ctx context.Context, code string, transaction signInTransaction) (*http.Response, error) {
	request, err := tokenRequest(ctx, code, transaction)
	if err != nil {
		return nil, err
	}
	return httpClient.Do(request)
}
```

```java
private static HttpRequest.Builder tokenRequest(Callback callback) {
  String body =
      form(
          Map.of(
              "grant_type",
              "authorization_code",
              "code",
              callback.code(),
              "redirect_uri",
              callback.transaction().redirectUri(),
              "client_id",
              CLIENT_ID,
              "code_verifier",
              callback.transaction().verifier()));
  return HttpRequest.newBuilder(URI.create(TOKEN_URL))
      .timeout(Duration.ofSeconds(15))
      .header("Content-Type", "application/x-www-form-urlencoded")
      .header("Accept", "application/json")
      .POST(HttpRequest.BodyPublishers.ofString(body));
}

public static HttpResponse<InputStream> exchangePublicClientCode(Callback callback)
    throws Exception {
  return HTTP.send(tokenRequest(callback).build(), HttpResponse.BodyHandlers.ofInputStream());
}
```

```csharp
public static async Task<JsonElement> ExchangePublicCodeAsync(string code, Transaction transaction)
{
    using HttpRequestMessage request = TokenRequest(code, transaction);
    return await RequestJsonAsync(request, TimeSpan.FromSeconds(15));
}
private static HttpRequestMessage TokenRequest(string code, Transaction transaction) => new(
    HttpMethod.Post, "https://auth.openai.com/api/accounts/oauth/token")
{
    Content = new FormUrlEncodedContent(new Dictionary<string, string>
    {
        ["grant_type"] = "authorization_code",
        ["code"] = code,
        ["redirect_uri"] = RedirectUri,
        ["client_id"] = ClientId,
        ["code_verifier"] = transaction.Verifier
    })
};
```

```ruby
def exchange_public_client_code(code, transaction)
  request = Net::HTTP::Post.new(TOKEN_ENDPOINT)
  request["Accept"] = "application/json"
  request.set_form_data(
    grant_type: "authorization_code",
    code: code,
    redirect_uri: transaction[:redirect_uri],
    client_id: CLIENT_ID,
    code_verifier: transaction[:code_verifier]
  )
  request_json(TOKEN_ENDPOINT, request, 15)
end
```


### Confidential client

If OpenAI provisioned a confidential client with `client_secret_basic`, use its
client secret to authenticate the backend token request. Keep PKCE in this flow.

```typescript
export async function exchangeConfidentialClientCode(
  code: string,
  transaction: SignInTransaction
) {
  const clientSecret = process.env.OPENAI_CLIENT_SECRET;
  if (!clientSecret) {
    throw new Error("The confidential client requires its client secret.");
  }

  const encodeFormComponent = (value: string) =>
    new URLSearchParams({ value }).toString().slice("value=".length);
  const basicAuthorization = Buffer.from(
    `${encodeFormComponent(clientId)}:${encodeFormComponent(clientSecret)}`
  ).toString("base64");

  return fetch(tokenEndpoint, {
    method: "POST",
    headers: {
      accept: "application/json",
      "content-type": "application/x-www-form-urlencoded",
      authorization: `Basic ${basicAuthorization}`,
    },
    body: new URLSearchParams({
      grant_type: "authorization_code",
      code,
      redirect_uri: transaction.redirectUri,
      client_id: clientId,
      code_verifier: transaction.codeVerifier,
    }),
  });
}
```

```python
def exchange_confidential_client_code(code, transaction):
    client_secret = os.environ.get("OPENAI_CLIENT_SECRET")
    if not client_secret:
        raise ValueError("The confidential client requires its client secret")
    credentials = f"{quote_plus(CLIENT_ID)}:{quote_plus(client_secret)}"
    authorization = base64.b64encode(credentials.encode("ascii")).decode("ascii")
    return httpx.post(
        TOKEN_ENDPOINT,
        headers={
            "accept": "application/json",
            "authorization": f"Basic {authorization}",
        },
        data={
            "grant_type": "authorization_code",
            "code": code,
            "redirect_uri": transaction.redirect_uri,
            "client_id": CLIENT_ID,
            "code_verifier": transaction.code_verifier,
        },
        timeout=15,
        follow_redirects=False,
    )
```

```go
func exchangeConfidentialClientCode(ctx context.Context, code string, transaction signInTransaction) (*http.Response, error) {
	secret := os.Getenv("OPENAI_CLIENT_SECRET")
	if secret == "" {
		return nil, errors.New("the confidential client requires its client secret")
	}
	request, err := tokenRequest(ctx, code, transaction)
	if err != nil {
		return nil, err
	}
	request.SetBasicAuth(url.QueryEscape(clientID), url.QueryEscape(secret))
	return httpClient.Do(request)
}
```

```java
public static HttpResponse<InputStream> exchangeConfidentialClientCode(Callback callback)
    throws Exception {
  String secret = System.getenv("OPENAI_CLIENT_SECRET");
  if (secret == null || secret.isBlank())
    throw new IllegalStateException("Client secret required");
  String basic =
      Base64.getEncoder()
          .encodeToString(
              (encode(CLIENT_ID) + ":" + encode(secret)).getBytes(StandardCharsets.UTF_8));
  return HTTP.send(
      tokenRequest(callback).header("Authorization", "Basic " + basic).build(),
      HttpResponse.BodyHandlers.ofInputStream());
}
```

```csharp
public static async Task<JsonElement> ExchangeConfidentialCodeAsync(string code, Transaction transaction)
{
    string secret = Environment.GetEnvironmentVariable("OPENAI_CLIENT_SECRET")
        ?? throw new InvalidOperationException("Missing client secret.");
    ArgumentException.ThrowIfNullOrWhiteSpace(secret);
    using HttpRequestMessage request = TokenRequest(code, transaction);
    string credentials = HttpUtility.UrlEncode(ClientId) + ":" + HttpUtility.UrlEncode(secret);
    request.Headers.Authorization = new AuthenticationHeaderValue("Basic",
        Convert.ToBase64String(Encoding.UTF8.GetBytes(credentials)));
    return await RequestJsonAsync(request, TimeSpan.FromSeconds(15));
}
```

```ruby
def exchange_confidential_client_code(code, transaction)
  secret = ENV.fetch("OPENAI_CLIENT_SECRET")
  raise ArgumentError, "Missing client secret" unless nonempty?(secret)

  request = Net::HTTP::Post.new(TOKEN_ENDPOINT)
  request["Accept"] = "application/json"
  credentials = [CLIENT_ID, secret].map { |value| URI.encode_www_form_component(value) }.join(":")
  request["Authorization"] = "Basic #{Base64.strict_encode64(credentials)}"
  request.set_form_data(
    grant_type: "authorization_code",
    code: code,
    redirect_uri: transaction[:redirect_uri],
    client_id: CLIENT_ID,
    code_verifier: transaction[:code_verifier]
  )
  request_json(TOKEN_ENDPOINT, request, 15)
end
```


Send the secret only through the HTTP Basic authorization header. Don't add it to
the form body. A missing or invalid secret causes the request to fail; OpenAI
doesn't fall back to public-client authentication. Never expose the secret in
client-side code, logs, URLs, agent output, or source control.

### Validate the token response

After either request, check the response before using the returned ID token.

```typescript
export async function readIdentityToken(tokenResponse: Response) {
  if (!tokenResponse.ok) {
    const requestId =
      tokenResponse.headers.get("openai-request-id") ??
      tokenResponse.headers.get("x-request-id");
    console.error("OpenAI token exchange failed", {
      status: tokenResponse.status,
      requestId,
    });
    throw new Error("OpenAI token exchange failed.");
  }

  const tokens = await tokenResponse.json();
  if (typeof tokens.id_token !== "string") {
    throw new Error("The token response did not contain an ID token.");
  }
  return tokens.id_token;
}
```

```python
def read_identity_token(token_response):
    if not token_response.is_success:
        request_id = token_response.headers.get(
            "openai-request-id", token_response.headers.get("x-request-id")
        )
        logging.error(
            "OpenAI token exchange failed: status=%s request_id=%s",
            token_response.status_code,
            request_id,
        )
        raise ValueError("OpenAI token exchange failed")
    tokens = token_response.json()
    if (
        not isinstance(tokens, dict)
        or not isinstance(tokens.get("id_token"), str)
        or not tokens["id_token"]
    ):
        raise ValueError("The token response did not contain an ID token")
    return tokens["id_token"]
```

```go
func readIdentityToken(response *http.Response) (string, error) {
	defer response.Body.Close()
	if response.StatusCode < 200 || response.StatusCode >= 300 {
		requestID := response.Header.Get("openai-request-id")
		if requestID == "" {
			requestID = response.Header.Get("x-request-id")
		}
		log.Printf("OpenAI token exchange failed: status=%d request_id=%q", response.StatusCode, requestID)
		return "", errors.New("OpenAI token exchange failed")
	}
	var tokens struct {
		IDToken string `json:"id_token"`
	}
	data, err := io.ReadAll(io.LimitReader(response.Body, 1<<20))
	if err != nil {
		return "", err
	}
	if json.Unmarshal(data, &tokens) != nil || strings.TrimSpace(tokens.IDToken) == "" {
		return "", errors.New("the token response did not contain an ID token")
	}
	return tokens.IDToken, nil
}
```

```java
public static String readIdentityToken(HttpResponse<InputStream> response) throws Exception {
  byte[] body = readBody(response.body(), Duration.ofSeconds(15));
  if (response.statusCode() < 200 || response.statusCode() >= 300) {
    String requestId =
        response
            .headers()
            .firstValue("openai-request-id")
            .orElse(response.headers().firstValue("x-request-id").orElse(""));
    System.err.println(
        "Token exchange failed: status="
            + response.statusCode()
            + " request_id="
            + JSON.writeValueAsString(requestId));
    throw new IllegalStateException("Token exchange failed");
  }
  JsonNode token = JSON.readTree(body).path("id_token");
  if (!token.isTextual() || token.asText().isBlank())
    throw new IllegalArgumentException("Missing ID token");
  return token.asText();
}
```

```csharp
public static string ReadIdentityToken(JsonElement tokens) =>
    tokens.TryGetProperty("id_token", out JsonElement value) &&
    value.ValueKind == JsonValueKind.String && !string.IsNullOrWhiteSpace(value.GetString())
        ? value.GetString()! : throw new ArgumentException("The response did not contain an ID token.");

private static async Task<JsonElement> RequestJsonAsync(HttpRequestMessage request, TimeSpan timeout)
{
    // One deadline covers headers and the complete body, including slow responses.
    using CancellationTokenSource deadline = new(timeout);
    using HttpClientHandler handler = new() { AllowAutoRedirect = false };
    using HttpClient http = new(handler);
    request.Headers.Accept.Add(new MediaTypeWithQualityHeaderValue("application/json"));
    using HttpResponseMessage response = await http.SendAsync(request,
        HttpCompletionOption.ResponseHeadersRead, deadline.Token);
    if (!response.IsSuccessStatusCode)
        throw new HttpRequestException($"OpenAI OAuth request failed: HTTP {(int)response.StatusCode}.");
    await response.Content.LoadIntoBufferAsync(1_048_576, deadline.Token);
    using JsonDocument document = JsonDocument.Parse(await response.Content.ReadAsByteArrayAsync(deadline.Token));
    return document.RootElement.Clone();
}
```

```ruby
def read_identity_token(tokens)
  # request_json rejects non-success status codes without logging tokens.
  unless tokens.is_a?(Hash) && nonempty?(tokens["id_token"])
    raise ArgumentError, "The token response did not contain an ID token"
  end

  tokens["id_token"]
end
```


For standard identity-only sign-in, the required artifact is `id_token`. Don't
require an OpenAI `access_token` or `refresh_token`; they aren't part of the
standard identity-only client contract.

## 6. Verify the ID token

Verify the JWT signature against the issuer's JWKS before trusting identity
claims. Check the issuer, audience, expiration, and original nonce. The TypeScript
example initializes `jwks` with `createRemoteJWKSet` from `jose`; Python uses
`PyJWKClient` from PyJWT. Both use the discovery document's `jwks_uri`.

```typescript
export async function verifyOpenAiIdentity(
  idToken: string | Uint8Array<ArrayBufferLike>,
  expectedNonce: string
) {
  const { payload } = await jwtVerify(idToken, jwks, {
    issuer,
    audience: clientId,
    requiredClaims: ["sub", "exp", "iat"],
    clockTolerance: 5,
  });

  if (payload.nonce !== expectedNonce) {
    throw new Error("The ID token nonce did not match.");
  }
  if (typeof payload.sub !== "string" || !payload.sub) {
    throw new Error("The ID token did not contain a subject.");
  }
  if (
    payload.sid !== undefined &&
    (typeof payload.sid !== "string" || !payload.sid.trim())
  ) {
    throw new Error("The ID token contained an invalid session identifier.");
  }

  return payload;
}
```

```python
def verify_openai_identity(id_token, expected_nonce):
    header = jwt.get_unverified_header(id_token)
    if (
        header.get("alg") != "RS256"
        or not isinstance(header.get("kid"), str)
        or not header["kid"]
    ):
        raise jwt.InvalidTokenError("Invalid ID token signing header")
    key = jwks.get_signing_key_from_jwt(id_token)
    identity = jwt.decode(
        id_token,
        key.key,
        algorithms=["RS256"],
        issuer=ISSUER,
        audience=CLIENT_ID,
        options={"require": ["iss", "aud", "sub", "exp", "iat", "nonce"]},
        leeway=5,
    )
    nonce = identity.get("nonce")
    if not isinstance(nonce, str) or not secrets.compare_digest(
        nonce.encode(), expected_nonce.encode()
    ):
        raise jwt.InvalidTokenError("The ID token nonce did not match")
    if not isinstance(identity["sub"], str) or not identity["sub"].strip():
        raise jwt.InvalidTokenError("The ID token did not contain a subject")
    if "sid" in identity and (
        not isinstance(identity["sid"], str) or not identity["sid"].strip()
    ):
        raise jwt.InvalidTokenError(
            "The ID token contained an invalid session identifier"
        )
    return identity
```

```go
// Resolve keys only from the configured issuer, never a URL supplied by a token.
func signingKey(ctx context.Context, token *jwt.Token) (any, error) {
	kid, ok := token.Header["kid"].(string)
	if token.Method != jwt.SigningMethodRS256 || !ok || strings.TrimSpace(kid) == "" {
		return nil, errors.New("invalid ID token signing header")
	}
	ctx, cancel := context.WithTimeout(ctx, 5*time.Second)
	defer cancel()
	request, err := http.NewRequestWithContext(ctx, http.MethodGet, jwksURL, nil)
	if err != nil {
		return nil, err
	}
	response, err := httpClient.Do(request)
	if err != nil {
		return nil, err
	}
	defer response.Body.Close()
	if response.StatusCode != http.StatusOK {
		return nil, errors.New("could not retrieve signing keys")
	}
	var keys struct {
		Keys []struct{ Kid, Kty, Alg, Use, N, E string }
	}
	data, err := io.ReadAll(io.LimitReader(response.Body, 1<<20))
	if err != nil {
		return nil, err
	}
	if err := json.Unmarshal(data, &keys); err != nil {
		return nil, errors.New("invalid signing key response")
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
		return nil, errors.New("unknown signing key")
	}
	return selected, nil
}

func verifyOpenAIIdentity(ctx context.Context, rawToken, expectedNonce string) (jwt.MapClaims, error) {
	claims := jwt.MapClaims{}
	_, err := jwt.ParseWithClaims(rawToken, claims, func(token *jwt.Token) (any, error) { return signingKey(ctx, token) },
		jwt.WithValidMethods([]string{"RS256"}), jwt.WithIssuer(issuer), jwt.WithAudience(clientID), jwt.WithExpirationRequired(), jwt.WithIssuedAt(), jwt.WithJSONNumber(), jwt.WithLeeway(5*time.Second))
	if err != nil {
		return nil, errors.New("invalid OpenAI identity token")
	}
	nonce, _ := claims["nonce"].(string)
	subject, _ := claims["sub"].(string)
	issuedAt, err := claims.GetIssuedAt()
	if err != nil || issuedAt == nil || expectedNonce == "" || subtle.ConstantTimeCompare([]byte(nonce), []byte(expectedNonce)) != 1 || strings.TrimSpace(subject) == "" {
		return nil, errors.New("invalid identity claims")
	}
	if sid, exists := claims["sid"]; exists {
		if value, ok := sid.(string); !ok || strings.TrimSpace(value) == "" {
			return nil, errors.New("invalid session identifier")
		}
	}
	return claims, nil
}
```

```java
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

public static DecodedJWT verifyOpenAIIdentity(String rawToken, String expectedNonce)
    throws Exception {
  DecodedJWT untrusted = JWT.decode(rawToken);
  DecodedJWT identity =
      JWT.require(Algorithm.RSA256(signingKey(untrusted), null))
          .withIssuer(ISSUER)
          .withAudience(CLIENT_ID)
          .withClaimPresence("exp")
          .withClaimPresence("iat")
          .acceptLeeway(5)
          .build()
          .verify(rawToken);
  if (identity.getIssuedAtAsInstant() == null
      || identity.getExpiresAtAsInstant() == null
      || !identity.getExpiresAtAsInstant().isAfter(identity.getIssuedAtAsInstant())
      || expectedNonce == null
      || expectedNonce.isBlank()
      || !equal(identity.getClaim("nonce").asString(), expectedNonce)
      || identity.getSubject() == null
      || identity.getSubject().isBlank())
    throw new IllegalArgumentException("Invalid identity claims");
  if (identity.getClaims().containsKey("sid")
      && (identity.getClaim("sid").asString() == null
          || identity.getClaim("sid").asString().isBlank()))
    throw new IllegalArgumentException("Invalid session ID");
  return identity;
}
```

```csharp
public static async Task<JwtSecurityToken> VerifyIdentityAsync(string idToken, string expectedNonce)
{
    ArgumentException.ThrowIfNullOrWhiteSpace(expectedNonce);
    JwtSecurityTokenHandler handler = new() { MapInboundClaims = false, MaximumTokenSizeInBytes = 65536 };
    JwtSecurityToken untrusted = handler.ReadJwtToken(idToken);
    if (untrusted.Header.Alg != SecurityAlgorithms.RsaSha256 || string.IsNullOrWhiteSpace(untrusted.Header.Kid))
        throw new SecurityTokenException("Invalid signing header.");
    using HttpRequestMessage request = new(HttpMethod.Get, "https://auth.openai.com/.well-known/jwks.json");
    JsonElement document = await RequestJsonAsync(request, TimeSpan.FromSeconds(5));
    JsonWebKey[] keys = new JsonWebKeySet(document.GetRawText()).Keys
        .Where(key => key.Kid == untrusted.Header.Kid).ToArray();
    if (keys.Length != 1 || keys[0].Kty != "RSA" || keys[0].KeySize < 2048 ||
        (!string.IsNullOrEmpty(keys[0].Use) && keys[0].Use != "sig") ||
        (!string.IsNullOrEmpty(keys[0].Alg) && keys[0].Alg != SecurityAlgorithms.RsaSha256) ||
        (keys[0].KeyOps.Count > 0 && !keys[0].KeyOps.Contains("verify")))
        throw new SecurityTokenException("Unknown or invalid signing key.");
    handler.ValidateToken(idToken, new TokenValidationParameters
    {
        ValidIssuer = Issuer,
        ValidAudience = ClientId,
        IssuerSigningKey = keys[0],
        ValidAlgorithms = [SecurityAlgorithms.RsaSha256],
        RequireSignedTokens = true,
        RequireExpirationTime = true,
        ValidateIssuerSigningKey = true,
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ClockSkew = TimeSpan.FromSeconds(5)
    }, out SecurityToken validated);
    JwtSecurityToken identity = (JwtSecurityToken)validated;
    string? nonce = identity.Payload.GetValueOrDefault("nonce") as string;
    long now = DateTimeOffset.UtcNow.ToUnixTimeSeconds();
    using JsonDocument payload = JsonDocument.Parse(identity.Payload.SerializeToJson());
    if (!payload.RootElement.TryGetProperty("sub", out JsonElement subject) ||
        subject.ValueKind != JsonValueKind.String || string.IsNullOrWhiteSpace(subject.GetString()) ||
        !SecureEquals(nonce, expectedNonce) ||
        !payload.RootElement.TryGetProperty("iat", out JsonElement iat) ||
        !iat.TryGetInt64(out long issued) || issued > now + 5 ||
        (identity.Payload.ContainsKey("sid") && string.IsNullOrWhiteSpace(identity.Payload["sid"] as string)))
        throw new SecurityTokenException("Invalid identity claims.");
    string? authorizedParty = identity.Payload.GetValueOrDefault("azp") as string;
    if ((identity.Audiences.Count() > 1 || identity.Payload.ContainsKey("azp")) && authorizedParty != ClientId)
        throw new SecurityTokenException("Invalid authorized party.");
    return identity;
}
```

```ruby
def verify_openai_identity(id_token, expected_nonce)
  identity, = JWT.decode(
    id_token, signing_key(id_token), true,
    algorithms: ["RS256"], iss: ISSUER, verify_iss: true,
    aud: CLIENT_ID, verify_aud: true, leeway: 5,
    required_claims: ["iss", "aud", "sub", "exp", "iat", "nonce"]
  )
  now = Time.now.to_f
  nonce = identity["nonce"]
  valid = numeric_date?(identity["iat"]) && identity["iat"] <= now + 5 &&
          numeric_date?(identity["exp"]) && identity["exp"] > now - 5 &&
          nonempty?(nonce) && nonce.bytesize == expected_nonce.bytesize &&
          OpenSSL.fixed_length_secure_compare(nonce, expected_nonce) &&
          nonempty?(identity["sub"]) && (!identity.key?("sid") || nonempty?(identity["sid"]))
  unless valid
    raise ArgumentError, "Invalid identity claims"
  end
  if (identity["aud"].is_a?(Array) && identity["aud"].length > 1 && identity["azp"] != CLIENT_ID) ||
     (identity.key?("azp") && identity["azp"] != CLIENT_ID)
    raise ArgumentError, "Invalid authorized party"
  end

  identity
end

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
```


Use a maintained JWT library, allow only a small clock-skew tolerance, cache JWKS
responsibly, and refresh keys when an unfamiliar `kid` appears. This example
always sends a nonce and requires the same value in the ID token.

### Email availability and verification

When you request the `email` scope, successful website sign-ins are currently
expected to include `email` and `email_verified: true`. If the user's email is
missing or unverified, OpenAI prompts the user to provide or verify an email
address with a one-time code before completing sign-in.

Requesting the `email` scope does not guarantee that the ID token includes an
`email` claim or that `email_verified` is `true`. Your application must handle
a missing `email` claim and an `email_verified` claim that is `false` or absent.
Treat an email as verified only when `email` is nonempty and `email_verified` is
the boolean `true`. If your application requires a verified email, collect and
verify it when these conditions are not met.

### Sample ID token

This decoded ID token illustrates the unverified-email case that your application
must still handle:

```json
{
  "iss": "https://auth.openai.com",
  "sub": "Bo0QaQ2FivlsFyUOPhtpz7lZvG486y5QLLXmeNeR2N1QBo1TsroPxQ",
  "aud": ["oaiapp_EHBV7pzdMtehZ7j6Ypgyje-F"],
  "nonce": "DAkt1BdJ869SA4mFj92yRKUtj_4OKQJV",
  "auth_time": 1769045114,
  "email": "alex.morgan@example.com",
  "email_verified": false,
  "name": "Alex Morgan",
  "sid": "sid_i8EACl9LcyfQ4x57YfBHonV1P3K--tH_qDYUalZ0I0albTB2c6-Btl5hFWQ",
  "https://api.openai.com/auth": {
    "per_user_salt": "X-QSrbN76aI"
  },
  "iat": 1769045118,
  "exp": 1769048718,
  "jti": "eca69a1bcc0b1489898eeb63acf33340",
  "at_hash": "3bigLYzG30QQKOaO4N1Pkw"
}
```

| Field                         | What it means                                                                                                                   |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `iss`                         | **Issuer:** the OpenAI auth server that issued the token.                                                                       |
| `sub`                         | **User ID:** identifies the OpenAI user to your app.                                                                            |
| `aud`                         | **Audience:** the client ID of the app that should receive this token.                                                          |
| `nonce`                       | **Sign-in request reference:** matches the value your app sent when starting sign-in.                                           |
| `auth_time`                   | **Authentication time:** when the user authenticated, in Unix seconds.                                                          |
| `email`                       | The user's email address.                                                                                                       |
| `email_verified`              | Whether OpenAI has verified the email address.                                                                                  |
| `name`                        | The user's display name.                                                                                                        |
| `sid`                         | **OpenAI session reference:** an opaque ID, separate from the partner-provided `ext_login_session_id`.                          |
| `https://api.openai.com/auth` | A container for OpenAI-specific fields.                                                                                         |
| `per_user_salt`               | A nested field in `https://api.openai.com/auth` that OpenAI uses to generate anonymous identifiers. Treat this value as opaque. |
| `iat`                         | **Issued at:** when OpenAI created the token, in Unix seconds.                                                                  |
| `exp`                         | **Expires at:** when the token expires, in Unix seconds.                                                                        |
| `jti`                         | **Token ID:** uniquely identifies this token.                                                                                   |
| `at_hash`                     | **Access-token hash:** checks that an accompanying access token matches this ID token, if OpenAI issues one.                    |

## 7. Find, create, or link the local account

Use the verified OpenAI `sub` as the stable external identity. Include the issuer
and client to prevent collisions across providers and environments. Store this
mapping and look it up before matching by email, so returning users keep the
same account if their email address changes.

```typescript
export function externalIdentityFor(identity: JWTPayload) {
  return {
    provider: "openai",
    issuer,
    clientId,
    subject: identity.sub,
    email: identity.email ?? null,
    name: identity.name ?? null,
    picture: identity.picture ?? null,
  };
}
```

```python
def external_identity_for(identity):
    return {
        "provider": "openai",
        "issuer": ISSUER,
        "client_id": CLIENT_ID,
        "subject": identity["sub"],
        "email": identity.get("email"),
        "name": identity.get("name"),
        "picture": identity.get("picture"),
    }


def find_linked_account(identity):
    return accounts.get((ISSUER, CLIENT_ID, identity["sub"]))


def link_account(identity, local_user):
    # Call only after identity verification and your account-linking consent flow.
    accounts[(ISSUER, CLIENT_ID, identity["sub"])] = local_user
```

```go
func externalIdentityFor(identity jwt.MapClaims) map[string]any {
	return map[string]any{"provider": "openai", "issuer": issuer, "client_id": clientID, "subject": identity["sub"], "email": identity["email"], "name": identity["name"], "picture": identity["picture"]}
}

func findLinkedAccount(identity jwt.MapClaims) string {
	subject, _ := identity["sub"].(string)
	store.Lock()
	defer store.Unlock()
	return store.accounts[[3]string{issuer, clientID, subject}]
}

func linkAccount(identity jwt.MapClaims, localUserID string) {
	// Call only after identity verification and explicit account-linking consent.
	subject, _ := identity["sub"].(string)
	store.Lock()
	defer store.Unlock()
	store.accounts[[3]string{issuer, clientID, subject}] = localUserID
}
```

```java
public record IdentityKey(String issuer, String clientId, String subject) {}

public static Map<String, Object> externalIdentityFor(DecodedJWT identity) {
  Map<String, Object> external = new LinkedHashMap<>();
  external.put("provider", "openai");
  external.put("issuer", ISSUER);
  external.put("client_id", CLIENT_ID);
  external.put("subject", identity.getSubject());
  for (String name : new String[] {"email", "name", "picture"})
    external.put(name, identity.getClaim(name).asString());
  return external;
}

public static synchronized String findLinkedAccount(DecodedJWT identity) {
  return ACCOUNTS.get(new IdentityKey(ISSUER, CLIENT_ID, identity.getSubject()));
}

public static synchronized void linkAccount(DecodedJWT identity, String localUserId) {
  // Call only with a verified identity, an authenticated local user, and explicit linking
  // consent.
  if (localUserId == null || localUserId.isBlank())
    throw new IllegalArgumentException("Missing local user");
  ACCOUNTS.put(new IdentityKey(ISSUER, CLIENT_ID, identity.getSubject()), localUserId);
}
```

```csharp
public string? FindLinkedAccount(JwtSecurityToken verifiedIdentity)
{
    lock (gate) return accounts.GetValueOrDefault(verifiedIdentity.Subject);
}
public void LinkAccount(JwtSecurityToken verifiedIdentity, string authenticatedLocalUserId, bool consentGranted)
{
    // Only pass the token returned by VerifyIdentityAsync, after the host
    // authenticates the local account and verifies its consent POST's CSRF token.
    ArgumentException.ThrowIfNullOrWhiteSpace(authenticatedLocalUserId);
    if (!consentGranted) throw new ArgumentException("Account-linking consent is required.");
    lock (gate)
    {
        string? existing = accounts.GetValueOrDefault(verifiedIdentity.Subject);
        if (existing is not null && existing != authenticatedLocalUserId)
            throw new InvalidOperationException("Identity is already linked.");
        if (existing is null && accounts.Count >= 1024)
            throw new InvalidOperationException("Account store is full.");
        // This store is scoped to the fixed issuer and client above. Never merge by email.
        accounts[verifiedIdentity.Subject] = authenticatedLocalUserId;
    }
}
```

```ruby
def external_identity_for(identity)
  {
    provider: "openai",
    issuer: ISSUER,
    client_id: CLIENT_ID,
    subject: identity.fetch("sub"),
    email: identity["email"],
    name: identity["name"],
    picture: identity["picture"]
  }
end

def find_linked_account(identity)
  @lock.synchronize { @accounts[[ISSUER, CLIENT_ID, identity.fetch("sub")]] }
end

def link_account(identity, local_user)
  # Only call after verification and explicit account-linking consent.
  # Never select or merge accounts using the email claim alone.
  @lock.synchronize do
    key = [ISSUER, CLIENT_ID, identity.fetch("sub")]
    if @accounts.key?(key) && @accounts[key].fetch("id") != local_user.fetch("id")
      raise ArgumentError, "Identity is already linked"
    end

    @accounts[key] = local_user.dup.freeze
  end
end
```


Apply an explicit account-linking policy:

1. If the OpenAI subject is already linked, sign in to the linked local account.
2. If the subject isn't linked and the verified ID token has `email_verified: true`, you can use a matching email address to link and sign in to an existing local account. Store the OpenAI identity mapping for future sign-ins.
3. If a signed-in user adds ChatGPT as a sign-in method, provide a way to confirm and link the accounts. If `email_verified` is false or absent, require your existing account-ownership verification before linking by email.
4. If no account exists, allow account creation according to your product, onboarding, and enterprise policies.

## 8. Create your application session

After verification and account resolution, issue your own first-party session.
The helper below receives your HTTP response, the resolved local user, and the
verified ID-token claims. It stores the issuer, client ID, subject, and optional
`sid` with the app session so you can identify sessions affected by an
[account security notification](https://developers.openai.com/siwc/account-security-notification).

```typescript
export function createApplicationSession(
  response: {
    setHeader: (arg0: string, arg1: string) => void;
    writeHead: (arg0: number, arg1: { Location: string }) => void;
    end: () => void;
  },
  localUser: { id: string },
  identity: JWTPayload
) {
  const sessionId = randomValue();
  sessions.set(sessionId, {
    userId: localUser.id,
    openai: {
      issuer: identity.iss,
      clientId,
      subject: identity.sub,
      sid: identity.sid ?? null,
    },
    expiresAt: Date.now() + 8 * 60 * 60 * 1000,
  });

  response.setHeader(
    "Set-Cookie",
    `__Host-session=${sessionId}; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=28800`
  );
  response.writeHead(302, { Location: "/app" });
  response.end();
}
```

```python
def create_application_session(local_user, identity):
    session_id = secrets.token_urlsafe(32)
    sessions[session_id] = {
        "user_id": local_user["id"],
        "openai": {
            "issuer": identity["iss"],
            "client_id": CLIENT_ID,
            "subject": identity["sub"],
            "sid": identity.get("sid"),
        },
        "expires_at": time.time() + 8 * 60 * 60,
    }
    return httpx.Response(
        302,
        headers={
            "Location": "/app",
            "Set-Cookie": f"__Host-session={session_id}; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=28800",
        },
    )


def finish_sign_in(browser_session_id, callback_url, *, confidential=False):
    code, transaction = consume_sign_in_transaction(browser_session_id, callback_url)
    exchange = (
        exchange_confidential_client_code
        if confidential
        else exchange_public_client_code
    )
    identity = verify_openai_identity(
        read_identity_token(exchange(code, transaction)), transaction.nonce
    )
    local_user = find_linked_account(identity)
    if local_user is None:
        raise ValueError(
            "Complete application account creation or explicit linking first"
        )
    return create_application_session(local_user, identity)
```

```go
type applicationSession struct {
	UserID, Issuer, ClientID, Subject, SID string
	ExpiresAt                              time.Time
}

func createApplicationSession(w http.ResponseWriter, localUserID string, identity jwt.MapClaims) error {
	sessionID, err := randomValue()
	if err != nil {
		return err
	}
	subject, _ := identity["sub"].(string)
	sid, _ := identity["sid"].(string)
	store.Lock()
	for id, session := range store.sessions {
		if !session.ExpiresAt.After(time.Now()) {
			delete(store.sessions, id)
		}
	}
	if len(store.sessions) >= 1024 {
		store.Unlock()
		return errors.New("too many application sessions")
	}
	store.sessions[sessionID] = applicationSession{UserID: localUserID, Issuer: issuer, ClientID: clientID, Subject: subject, SID: sid, ExpiresAt: time.Now().Add(8 * time.Hour)}
	store.Unlock()
	http.SetCookie(w, &http.Cookie{Name: "__Host-session", Value: sessionID, Path: "/", HttpOnly: true, Secure: true, SameSite: http.SameSiteLaxMode, MaxAge: 28800})
	w.Header().Set("Location", "/app")
	w.WriteHeader(http.StatusFound)
	return nil
}

func finishSignIn(ctx context.Context, w http.ResponseWriter, browserSessionID, callbackURL string, confidential bool) error {
	code, transaction, err := consumeSignInTransaction(browserSessionID, callbackURL)
	if err != nil {
		return err
	}
	exchange := exchangePublicClientCode
	if confidential {
		exchange = exchangeConfidentialClientCode
	}
	response, err := exchange(ctx, code, transaction)
	if err != nil {
		return err
	}
	rawToken, err := readIdentityToken(response)
	if err != nil {
		return err
	}
	identity, err := verifyOpenAIIdentity(ctx, rawToken, transaction.Nonce)
	if err != nil {
		return err
	}
	localUserID := findLinkedAccount(identity)
	if localUserID == "" {
		return errors.New("complete application account creation or explicit linking first")
	}
	return createApplicationSession(w, localUserID, identity)
}
```

```java
public record Session(
    String userId,
    String issuer,
    String clientId,
    String subject,
    String sid,
    Instant expiresAt) {}

public static synchronized void createApplicationSession(
    HttpExchange response, String localUserId, DecodedJWT identity) throws Exception {
  SESSIONS.values().removeIf(s -> !s.expiresAt().isAfter(Instant.now()));
  if (SESSIONS.size() >= 1024) throw new IllegalStateException("Too many sessions");
  String sessionId = randomValue();
  SESSIONS.put(
      sessionId,
      new Session(
          localUserId,
          ISSUER,
          CLIENT_ID,
          identity.getSubject(),
          identity.getClaim("sid").asString(),
          Instant.now().plusSeconds(28800)));
  response
      .getResponseHeaders()
      .add(
          "Set-Cookie",
          "__Host-session="
              + sessionId
              + "; Path=/; Secure; HttpOnly; SameSite=Lax; Max-Age=28800");
  response.getResponseHeaders().set("Location", "/app");
  response.sendResponseHeaders(302, -1);
  response.close();
}

public static void finishSignIn(
    HttpExchange response, String browserSessionId, URI callbackUrl, boolean confidential)
    throws Exception {
  Callback callback = consumeCallback(browserSessionId, callbackUrl);
  HttpResponse<InputStream> tokenResponse =
      confidential
          ? exchangeConfidentialClientCode(callback)
          : exchangePublicClientCode(callback);
  DecodedJWT identity =
      verifyOpenAIIdentity(readIdentityToken(tokenResponse), callback.transaction().nonce());
  String userId = findLinkedAccount(identity);
  if (userId == null)
    throw new IllegalStateException("Complete account creation or explicit linking first");
  createApplicationSession(response, userId, identity);
}
```

```csharp
public sealed record Session(string UserId, string Issuer, string ClientId,
        string Subject, string? Sid, DateTimeOffset ExpiresAt);
    public string CreateApplicationSession(string localUserId, JwtSecurityToken verifiedIdentity)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(localUserId);
        string id = RandomValue();
        lock (gate)
        {
            foreach (string key in sessions.Where(p => p.Value.ExpiresAt <= DateTimeOffset.UtcNow)
                .Select(p => p.Key).ToArray()) sessions.Remove(key);
            if (sessions.Count >= 1024) throw new InvalidOperationException("Session store is full.");
            sessions.Add(id, new(localUserId, Issuer, ClientId, verifiedIdentity.Subject,
                verifiedIdentity.Payload.GetValueOrDefault("sid") as string, DateTimeOffset.UtcNow.AddHours(8)));
        }
        // Return this as Set-Cookie on the host's redirect to /app. The host must
        // look up this session on protected routes and rotate any previous session.
        return $"__Host-session={id}; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=28800";
    }
}
```

```ruby
def create_application_session(local_user, identity)
  session_id = SecureRandom.urlsafe_base64(32, false)
  @lock.synchronize do
    @sessions.delete_if { |_, value| value[:expires_at] <= Time.now.to_f }
    raise "Too many application sessions" if @sessions.length >= 1024

    @sessions[session_id] = {
      user_id: local_user.fetch("id"),
      openai: {
        issuer: identity.fetch("iss"),
        client_id: CLIENT_ID,
        subject: identity.fetch("sub"),
        sid: identity["sid"]
      },
      expires_at: Time.now.to_f + 28_800
    }
  end
  [
    302, {
      "location" => "/app",
      "set-cookie" => "__Host-session=#{session_id}; Path=/; HttpOnly; Secure; SameSite=Lax; Max-Age=28800"
    }, []
  ]
end

def finish_sign_in(browser_session_id, callback_url, confidential: false)
  code, transaction = consume_sign_in_transaction(browser_session_id, callback_url)
  tokens = if confidential
             exchange_confidential_client_code(code, transaction)
           else
             exchange_public_client_code(code, transaction)
           end
  identity = verify_openai_identity(read_identity_token(tokens), transaction[:nonce])
  local_user = find_linked_account(identity)
  raise ArgumentError, "Complete account creation or explicit linking first" unless local_user

  create_application_session(local_user, identity)
end

end

application = ChatGPTWebsiteSignIn.new
```


Use an `HttpOnly`, `Secure`, `SameSite=Lax` session cookie. Don't return an ID token,
PKCE verifier, or client secret to browser JavaScript. Clear
the temporary sign-in cookie after completing the transaction.

Retain only the identity mapping and user information your application needs.
Avoid storing raw OpenAI ID tokens after verification unless a separately
documented requirement demands it.

## Test before launch

- Confirm the registered callback and requested `redirect_uri` match exactly.
- Generate fresh state, PKCE values, and a nonce for every sign-in.
- Check that missing, expired, reused, and mismatched transaction state is rejected.
- Exchange the code with the original verifier and registered client authentication method.
- Check that a confidential token request with a missing or invalid secret fails.
- Check that an ID token with an invalid signature, issuer, audience, expiration, or nonce is rejected.
- Clear temporary authorization state after success and failure.
- Confirm that signing out clears only the first-party application session.

Next, reuse this flow [in your ChatGPT plugin](https://developers.openai.com/siwc/chatgpt-plugin).