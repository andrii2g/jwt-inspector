# JWT Local Inspector

A single-file JWT decoder and signature verifier that runs directly in your browser.

The main goal is simple: open `index.html` from your local disk, paste a JWT, and inspect or verify it without using an online decoder, backend service, Docker container, npm package, or network connection.

## Usage

Download or clone this repository and open:

```text
index.html
```

You can open it directly from your file manager by double-clicking the file. The browser will load it as a local file.

That is the preferred usage mode.

## What it does

- Decodes the JWT header.
- Decodes the JWT payload.
- Verifies HMAC signatures with a shared secret.
- Verifies RSA, RSA-PSS, and ECDSA signatures with a public key.
- Checks common claims:
  - `exp`
  - `nbf`
  - `iat`
  - optional expected `iss`
  - optional expected `aud`
- Rejects `alg: none` during verification.
- Runs fully in the browser.
- Makes no network calls.
- Stores nothing.

## Supported algorithms

| Family | Algorithms | Key input |
|---|---|---|
| HMAC | `HS256`, `HS384`, `HS512` | Shared secret |
| RSA PKCS#1 v1.5 | `RS256`, `RS384`, `RS512` | Public key PEM, JWK, or JWKS |
| RSA-PSS | `PS256`, `PS384`, `PS512` | Public key PEM, JWK, or JWKS |
| ECDSA | `ES256`, `ES384`, `ES512` | Public key PEM, JWK, or JWKS |

## Key formats

### HMAC secrets

For `HS256`, `HS384`, and `HS512`, paste the shared secret and choose the correct input format:

- Plain text / UTF-8
- Base64 or Base64URL bytes
- Hex bytes

### Public key PEM

For `RS*`, `PS*`, and `ES*` algorithms, you can paste an SPKI public key:

```text
-----BEGIN PUBLIC KEY-----
...
-----END PUBLIC KEY-----
```

### JWK or JWKS

You can also paste a public JWK:

```json
{
  "kty": "RSA",
  "kid": "example-key-id",
  "n": "...",
  "e": "AQAB"
}
```

Or a JWKS object:

```json
{
  "keys": [
    {
      "kty": "RSA",
      "kid": "example-key-id",
      "n": "...",
      "e": "AQAB"
    }
  ]
}
```

When a JWT header contains `kid`, the tool uses it to select the matching key from the JWKS.

## Security notes

Decoding is not validation.

A JWT payload is trustworthy only when all relevant checks pass:

1. The signature is valid.
2. The algorithm is the one you expected.
3. The token is not expired.
4. The token is currently valid according to `nbf`.
5. The issuer matches your expected issuer.
6. The audience matches your expected audience.
7. Your application-specific authorization rules pass.

For extra safety, the HTML file includes a restrictive Content Security Policy with `connect-src 'none'`, so the page itself is not allowed to make network requests.

## Limitations

- This tool verifies signed compact JWT/JWS tokens only.
- It does not decrypt JWE tokens.
- It does not download JWKS URLs. Paste the JWK or JWKS JSON instead.
- It expects public key PEM values in SPKI format: `-----BEGIN PUBLIC KEY-----`.
- It does not accept certificates directly: `-----BEGIN CERTIFICATE-----`.
- It does not accept PKCS#1 RSA public keys directly: `-----BEGIN RSA PUBLIC KEY-----`.

To convert a PKCS#1 RSA public key to SPKI PEM, you can use:

```bash
openssl rsa -RSAPublicKey_in -in rsa-public-pkcs1.pem -pubout -out public-spki.pem
```
