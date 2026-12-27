# 📦 UNBOXED #12 · LOGIN WITH GOOGLE
### Password diya hi nahi, login kaise hua? (How does "Login with Google" log you in without a password?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Password diya hi nahi, login kaise hua?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (103 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

When you tap **"Login with Google"**, the app **never sees your password**. It sends you to Google, **Google checks who you are**, and the app gets back a **signed ID card** that says who you are. That card is the **ID token**.

- **OAuth 2.0** is about *permission*: what an app may do. That was [Day 07](../07-aadhaar-digilocker/).
- **OpenID Connect (OIDC)** sits on top of OAuth 2.0 and is about *login*: who you are.
- The app's **server** gets the ID token over a **back channel**, checks Google's **signature**, and only then logs you in.

The twist: attackers don't need your password if you **give** their app access yourself. This is called **consent phishing**.

> **Password Google ke paas… pehchaan tumhare paas. Bas "Allow" se pehle, padh lena.**
> Google keeps the password, you keep your identity. Just read the screen before you tap "Allow".

---

## 1. Why this exists

Every app wanting its own password leads to two bad habits:

- **A different password everywhere**, which you forget.
- **The same password everywhere**: one leak and every account falls.

<p align="center">
  <img src="media/frame-keys.jpg" width="240" alt="A row of golden keys, one for every app" />
  <img src="media/frame-leak.jpg" width="240" alt="One key gets a red LEAK tag" />
  <img src="media/frame-standard.jpg" width="240" alt="A big block on the road: OPENID CONNECT, LOGIN STANDARD" />
</p>

With "Login with Google", one trusted **identity provider** checks your password, and apps trust its answer.

---

## 2. The whole flow

```
  YOU (browser)              APP's SERVER                 GOOGLE (ID provider)
  ─────────────              ────────────                 ────────────────────
  tap "Login with Google"
   │
   ├─ redirect ─────────────────────────────────────────► sign-in page
   │   client_id, redirect_uri, scope=openid email,         you log in HERE
   │   state, nonce, PKCE challenge                         (password / passkey)
   │
   │ ◄──────────────── redirect back with ?code=…&state=… ─┘
   ├─ code ─────────────► check state
   │                      │
   │                      ├─ back channel: code + client secret ─► token endpoint
   │                      │                (+ PKCE verifier)
   │                      │ ◄──────────────── ID token (JWT) ────┘
   │                      │
   │                      ├─ verify: signature, iss, aud, exp, nonce
   │                      ├─ find user by sub
   │ ◄── session cookie ──┘
   ▼
  logged in ✅
```

<p align="center">
  <img src="media/frame-redirect.jpg" width="200" alt="The user walks across the zebra crossing toward the ID provider tower" />
  <img src="media/frame-client-id.jpg" width="200" alt="A visitor slip: CLIENT ID app-123, REDIRECT URI app.com/callback" />
  <img src="media/frame-provider-login.jpg" width="200" alt="The phone shows the ID provider's sign-in page with a fingerprint check" />
  <img src="media/frame-logged-in.jpg" width="200" alt="The app shows LOGGED IN with password: dash" />
</p>

### Step by step

| # | What happens | Where | Why it matters |
|---|---|---|---|
| 1 | App **redirects** you to Google with its **client ID** (the app's registered name) and **redirect URI** (where to send you back) | Your browser | Google knows which app is asking and where the answer may go |
| 2 | You sign in **on Google's page** | Google | Your password, fingerprint or passkey **never touches the app** |
| 3 | Google sends back an **authorization code** | Browser → app | Short-lived, **single-use**, and only delivered to the **registered** redirect URI |
| 4 | App's **server** swaps the code, plus its **client secret**, for tokens | **Back channel**: server ↔ Google | The tokens never pass through the browser or the URL |
| 5 | Server **verifies the ID token** | App's server | A forged or misdirected token gets rejected |
| 6 | Server finds the user by **`sub`** and creates its **own session** | App's server | From here on, it's a normal app session |

<p align="center">
  <img src="media/frame-code.jpg" width="200" alt="A ticket machine prints a one-time code slip with a burning fuse" />
  <img src="media/frame-callback.jpg" width="200" alt="The code slip bounces off a fake evil.site slot and lands in the app.com/callback letterbox" />
  <img src="media/frame-back-channel.jpg" width="200" alt="Underground cutaway: a capsule travels through the back-channel tube, NOT IN URL" />
</p>

---

## 3. The ID token: Google ka signed pehchaan patra

The ID token is a **JWT** (JSON Web Token): three parts joined by dots, `header.payload.signature`.

```
eyJhbGciOiJSUzI1NiIs…   ← header:    alg RS256, which key signed it
.eyJpc3MiOiJodHRwczov…  ← payload:   the claims below
.Xk3…                   ← signature: Google's private key over header + payload
```

| Claim | Meaning | Example |
|---|---|---|
| `iss` | Who issued it | `https://accounts.google.com` |
| `sub` | **Who you are**: a permanent, unique user ID | `1048…` |
| `aud` | **Which app** it was made for: that app's client ID | `app-123` |
| `exp` / `iat` | **Expires at** / issued at. Google's ID tokens last **up to 1 hour** | |
| `nonce` | The random value the app sent in step 1, which stops replays | |
| `email`, `name` | Profile details, only if the app asked for them | `user@…` |

<p align="center">
  <img src="media/frame-id-token.jpg" width="260" alt="The ID TOKEN card on a desk: sub 1048…, aud app-123, exp 1h, email user@…, with a seal" />
</p>

> The payload is only **encoded**, not encrypted. Anyone holding the token can read it. What they can't do is **change** it without breaking the signature.

### ID token vs access token

<p align="center">
  <img src="media/frame-id-vs-access.jpg" width="260" alt="A yellow DAY 07 access-token card above the blue ID token card: PERMISSION vs IDENTITY" />
</p>

| | **Access token** ([Day 07](../07-aadhaar-digilocker/)) | **ID token** (today) |
|---|---|---|
| Answers | What may this app **do**? | **Who** is this user? |
| Comes from | OAuth 2.0 | OpenID Connect |
| Read by | The API it's sent to | The app that logs you in |
| Format | Often opaque | Always a signed JWT |

---

## 4. How the server verifies it

Before trusting the token, the app's server checks:

1. **Signature:** was it really signed by Google? Check it against **Google's public keys**, which Google publishes.
2. **`iss`:** did `accounts.google.com` issue it?
3. **`aud`:** was it made **for me**, my own client ID? A valid token meant for another app must be rejected.
4. **`exp`:** has it expired?
5. **`nonce`:** does it match the value I sent?

Only then does it look up the user by `sub` and create a session.

<p align="center">
  <img src="media/frame-signature.jpg" width="200" alt="Close-up of the ID token card's signature: SIGNATURE ✓" />
  <img src="media/frame-checks.jpg" width="200" alt="A checklist board: signature, aud = me, exp, all ticked" />
  <img src="media/frame-sub.jpg" width="200" alt="A filing-cabinet drawer labelled sub: 1048… slides open" />
</p>

### Three more guards the reel didn't explain

| Guard | Stops | How |
|---|---|---|
| **`state`** | Login CSRF: a forged callback logging you into the attacker's account | Random value sent in step 1, must come back unchanged |
| **PKCE** | A stolen authorization code being used by someone else | The app proves it holds a secret that only it knows. The IETF's 2025 security best-practice RFC 9700 says servers **must** support it |
| **Exact redirect URI** | Codes being sent to an attacker's address | Google only redirects to URIs the app registered in advance |

---

## 5. The twist: consent phishing

<p align="center">
  <img src="media/frame-hacker.jpg" width="200" alt="A stall labelled HACKER KI APP with a FREE PDF TOOL sign" />
  <img src="media/frame-consent.jpg" width="200" alt="The real sign-in page shows FREE PDF TOOL wants to READ YOUR EMAIL, and the thumb taps Allow" />
  <img src="media/frame-mailbox.jpg" width="200" alt="The hacker opens the user's post box with a dark key" />
</p>

1. An attacker builds **their own app**, for example a "free PDF tool".
2. They send you a link. It opens the **real** Google sign-in page: no fake site, real login.
3. The consent screen says the app wants to **read your email**. You tap **Allow**.
4. The attacker's app now holds a token for your mailbox. **No password was stolen, and no OTP either**, so 2FA doesn't stop it.

The FBI issued a public warning about this in **September 2026** (IC3 PSA I-090126). A famous 2017 version used a fake app literally named "Google Docs".

### Changing your password often isn't enough

<p align="center">
  <img src="media/frame-password-changed.jpg" width="200" alt="A PASSWORD CHANGED stamp hits the hacker, but he keeps the key" />
  <img src="media/frame-revoke.jpg" width="200" alt="Settings: the REMOVE ACCESS toggle turns green, Access removed ✓" />
</p>

The app holds its own token, not your password. Changing your password **usually** doesn't revoke it. Google does revoke tokens with **Gmail scopes** on a password change, so "usually" is the honest word.

**Fix:** open your Google Account, go to **Security**, then the list of **third-party apps and services**, and **remove access** for anything you don't recognise. Menu names change sometimes, so look for "third-party" connections.

---

## 6. Three backend lessons

### ① Verify on the server
The browser is not yours to trust: anything in it can be edited. Check the token's signature, `aud` and `exp` **on your server**, every time.

<p align="center">
  <img src="media/frame-verify-server.jpg" width="240" alt="The ID token is checked at the server desk: SERVER CHECKS, BROWSER NAHI" />
</p>

> 🧠 **System design idea:** treat every client input as untrusted. Signed tokens are only useful if someone actually checks the signature.

### ② Immutable ID: `sub`, not email
Emails can change and can be reassigned. `sub` never changes for that user. Store users by `sub` (with `iss`), and treat email as a detail.

<p align="center">
  <img src="media/frame-sub-not-email.jpg" width="240" alt="Two users holding sub cards: EMAIL BADAL SAKTA HAI, SUB NAHI" />
</p>

> 🧠 **System design idea:** primary keys should be stable and meaningless. Never use a field the user can edit as your key.

### ③ Least privilege
Login needs only `openid email profile`. An app asking to read your mail, Drive or contacts **just to log you in** is a red flag, both for users and in code review.

<p align="center">
  <img src="media/frame-least-privilege.jpg" width="240" alt="Phone screen: NAME · EMAIL ticked green, READ MAIL / DRIVE / CONTACTS marked RED FLAG" />
</p>

> 🧠 **System design idea:** ask for the smallest scope that does the job, and ask for more only when the feature needs it.

---

## 7. Interview answer in 30 seconds

> "Login with Google uses OpenID Connect on top of OAuth 2.0. The app redirects the user to Google with its client ID, redirect URI, state, nonce and a PKCE challenge. The user signs in at Google, and Google redirects back with a one-time authorization code. The app's backend exchanges the code, with its client secret and PKCE verifier, for an ID token, which is a signed JWT. The backend verifies the signature with Google's public keys, then checks iss, aud, exp and nonce, finds the user by `sub`, and creates its own session."

**Likely follow-ups:** Why not put the token straight in the URL? What's the difference between an ID token and an access token? Why `sub` and not email? What does PKCE protect against? Why can a password change fail to stop consent phishing?

---

## 8. Glossary

| Term | Meaning |
|---|---|
| **OAuth 2.0** | A standard for giving an app limited **permission** to act for you |
| **OpenID Connect (OIDC)** | A layer on OAuth 2.0 for **login**: who you are |
| **Identity provider (IdP)** | The service that checks who you are, like Google |
| **Client ID** | The app's registered name with the identity provider |
| **Client secret** | A password that only the app's server knows |
| **Redirect URI** | The registered address where the provider sends you back |
| **Authorization code** | A short-lived, single-use slip that the server swaps for tokens |
| **Back channel** | A direct server-to-server call, not through the browser |
| **ID token** | A signed JWT saying who the user is |
| **Access token** | A token saying what an app may do |
| **JWT** | JSON Web Token: `header.payload.signature` |
| **Claim** | One field inside a JWT, like `sub` or `exp` |
| **`sub` / `aud` / `exp`** | Who the user is / which app it's for / when it expires |
| **PKCE** | "Pixie": proof that the app redeeming a code is the one that asked for it |
| **Scope** | What the app is asking for, like `email` or reading mail |
| **Consent phishing** | Tricking you into granting an attacker's app access on the real consent screen |

---

## 9. Sources

- Google: [OpenID Connect](https://developers.google.com/identity/openid-connect/openid-connect) · [Token types (ID token up to 1 hour)](https://cloud.google.com/docs/authentication/token-types) · [Using OAuth 2.0 to access Google APIs](https://developers.google.com/identity/protocols/oauth2) · [Use code model](https://developers.google.com/identity/oauth2/web/guides/use-code-model)
- Standards: [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) · [OAuth 2.0, RFC 6749](https://www.rfc-editor.org/rfc/rfc6749) · [PKCE, RFC 7636](https://www.rfc-editor.org/rfc/rfc7636) · [JWT, RFC 7519](https://www.rfc-editor.org/rfc/rfc7519) · [OAuth 2.0 Security Best Current Practice, RFC 9700](https://www.rfc-editor.org/rfc/rfc9700)
- Consent phishing: [FBI IC3 PSA I-090126 (Sept 2026)](https://www.ic3.gov/PSA/2026/PSA260901) · [Help Net Security](https://www.helpnetsecurity.com/2026/09/02/oauth-consent-phishing-fbi-warning/) · [TechRadar](https://techradar.com/pro/security/clicking-allow-on-a-google-and-microsoft-permission-screens-could-give-hackers-access-to-your-entire-account-fbi-warns)

---

*Backend Unboxed is an independent educational series and is not affiliated with Google. The reel shows a neutral "ID PROVIDER" with no real logos; app names, emails and IDs on screen are made up.*
