# 📦 UNBOXED #07 · AADHAAR + DIGILOCKER
### Verify ek-do second mein… par data kahan hai? (You enter an OTP and you're verified. So who has your data now?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Aadhaar OTP diya… ya apni poori detail?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (93 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

Your Aadhaar details stay in **UIDAI's central database**, called the **CIDR**. An app that verifies you with an OTP can get back just **yes or no**.

The twist: with the **same kind of OTP**, an app can make a different request called **e-KYC**. That one returns your **name, birth date, gender, address and photo**. So read the consent line before you type the OTP.

DigiLocker works differently again. An issued document, such as your driving licence, is kept as a **link** to the issuer's record. Apps get a limited **access token**, not your password. Three backend lessons hide here: **data minimisation, scoped tokens and a single source of truth.**

> **Achha system tumhara data nahi maangta… sirf jawab maangta hai.**
> A good system doesn't ask for your data. It only asks for the answer.

---

## 1. Data kahan hai? Where everything lives

| Data | Where it lives |
|---|---|
| **Aadhaar details** | UIDAI's central database (CIDR), run from two data centres: Hebbal (Bengaluru) and Manesar (Haryana) |
| **Issued documents** (licence, marksheet) | The issuer's own system. DigiLocker holds a **URI**, a link to the document |
| **Uploaded documents** (your own scans) | DigiLocker's storage |
| **Details you shared through e-KYC** | The company you shared them with also gets a copy |

<p align="center">
  <img src="media/frame-vault.jpg" width="260" alt="UIDAI's central database drawn as a vault, with name and address blurred behind glass" />
</p>

---

## 2. From OTP to VERIFIED

```
   YOU             APP'S BACKEND          LICENSED GATEWAY          UIDAI (CIDR)
   ───             ─────────────          ────────────────          ────────────
   consent ──────► ① OTP request ───────► pass on ────────────────► makes the OTP
   phone   ◄──────────────────────── SMS to your registered mobile ─────┘

   type OTP ─────► ② authentication ────► pass on ────────────────► OTP correct?
                   (encrypted PID block)
   VERIFIED ◄───── YES / NO ◄──────────── YES / NO ◄─────────────── YES / NO
```

1. **Consent:** you agree, and give your Aadhaar number or a **Virtual ID**.
2. **API call 1, OTP request:** the app's backend asks UIDAI to send an OTP.
3. **OTP:** UIDAI makes it and sends it to your **registered** mobile or email. The app sees only a masked version of the number.
4. **PID block:** the OTP you type goes into an **encrypted packet**.
5. **API call 2, authentication:** this is a separate call, linked to the first by the same transaction ID.
6. **Response:** `yes` or `no`. No name, no address.

<p align="center">
  <img src="media/frame-pid-block.jpg" width="260" alt="The OTP sealed inside an encrypted capsule, heading towards the vault" />
  <img src="media/frame-yes-only.jpg" width="260" alt="The vault's slot returns only YES, with name and address crossed out" />
</p>

**The gateway isn't in the reel.** To keep it short, the reel shows the app talking straight to UIDAI. In reality the request goes through a licensed gateway (**ASA**), and the company asking must be registered too (**AUA**).

**OTP rules worth knowing:**
- Only **one** OTP works at a time. A new one cancels the old one.
- Five unused OTPs within 30 minutes block new ones for 30 minutes.
- The message tells you when it expires. We found no fixed official number, so the reel doesn't give one.

**Is it really "ek-do second"?** We found no official UIDAI response time. The phrase covers only the machine's answer, not the time you spend waiting for the OTP and typing it.

---

## 3. The twist: same OTP, different API

To you, both screens can look the same. What the app receives is very different.

| | **Authentication API** | **e-KYC API** |
|---|---|---|
| The app asks | "Is this the right person?" | "Give me this person's details" |
| It receives | **Yes or no** | **Name, birth date, gender, address and photo** |
| Aadhaar number | Not returned | Full or **masked**, depending on the company's licence |
| Protection | Digitally signed | Signed, and **encrypted** for that company |

<p align="center">
  <img src="media/frame-two-apis.jpg" width="260" alt="Two identical OTP screens, one calling the authentication API and the other the e-KYC API" />
  <img src="media/frame-ekyc.jpg" width="260" alt="An e-KYC response card with name, birth date, address and photo, all made up" />
</p>

> 👀 **What to do:** OTP daalne se pehle, consent ki line padho. It should tell you what is being shared and why.

*The name, address and number in the reel are made up.*

---

## 4. DigiLocker: a link, not the paper

For an **issued** document, DigiLocker keeps a **URI**. Open the document and it is fetched from the issuer.

<p align="center">
  <img src="media/frame-issuer-link.jpg" width="260" alt="A glowing thread runs from the locker to the original licence on the issuer's shelf" />
</p>

Two things to remember:
- A scan you **upload yourself** is stored in DigiLocker.
- DigiLocker says issued documents are fetched in real time. It doesn't say whether anything is cached, so don't read this as "DigiLocker stores nothing".

---

## 5. How an app gets your document: OAuth 2.0

```
  APP                         DIGILOCKER                       YOU
  ───                         ──────────                       ───
  "I need the licence" ─────► its own sign-in page ──────────► sign in, check, allow
  access token  ◄──────────── token for what you allowed ◄──── consent
  token + "licence?" ───────► checks the token
  document      ◄──────────── sends the licence
```

You sign in on **DigiLocker's own page**, so the app doesn't need your DigiLocker PIN. It gets an **access token**, which works like a **hotel key card**:

| Key card | Token | Meaning |
|---|---|---|
| Opens one room | **Scope** | Only what you allowed |
| Stops working at checkout | **Expiry** | Works for a limited time |
| Reception can cancel it | **Revoke** | You can withdraw access |

<p align="center">
  <img src="media/frame-key-card.jpg" width="260" alt="An access token drawn as a hotel key card, with a ring that runs down as it expires" />
</p>

The example token in DigiLocker's spec lasts 3,600 seconds (one hour). A **refresh token** can renew it, so expiry alone doesn't always end access.

> Revoking stops **new** access. It doesn't by itself erase a copy the app has already downloaded. That is how OAuth works in general, not a statement from DigiLocker.

---

## 6. Three backend lessons

### ① Data minimisation: ask for the answer, not the data
Need to check someone's age? You may not need the birth date. "18+: yes" can be enough, and data you never collected can't leak from you.

<p align="center">
  <img src="media/frame-age-check.jpg" width="260" alt="An age check that needs only 18+ YES" />
</p>

*The age check is our design example, not a UIDAI feature we are describing.*

> 🧠 **System design idea:** return the smallest useful answer. A yes/no API is easier to protect than one that returns a full profile.

### ② Scoped tokens: give limited access, not the password
A password opens everything until you change it. A token opens one thing, for a while, and can be cancelled on its own.

> 🧠 **System design idea:** *least privilege.* Give each app only the access it needs, for only as long as it needs it.

### ③ Single source of truth: keep a link, not a copy
Every copy can go out of date, and every copy has to be protected. A link points to one original.

<p align="center">
  <img src="media/frame-copies.jpg" width="260" alt="One original surrounded by many copies, labelled more copies, more risk" />
</p>

> 🧠 **System design idea:** the trade-off is that if the original's server is down, the link may not work. Copies are faster and safer against outages, but harder to keep correct.

---

## 7. More system design hiding here

| In the system | System design concept |
|---|---|
| A new OTP cancels the old one | **Only one valid credential at a time** |
| Five unused OTPs, then a wait | **Rate limiting** |
| The same transaction ID in both calls | **Correlation ID** |
| Signed responses | **Integrity:** the app can check who sent it and that nothing changed |
| Two data centres, both working | **Active-active setup** |

---

## 8. How big is it?

| | Number |
|---|---|
| Aadhaar authentications in November 2025 | **231 crore** |
| e-KYC transactions in November 2025 | 47.19 crore |
| DigiLocker users, August 2026 | 72.43 crore+ |

That's about **890 authentications a second** on average (our own maths). These are the latest monthly Aadhaar figures we found.

---

## 9. Check your own Aadhaar

- **Authentication history:** the Aadhaar app shows when your Aadhaar was used. Look for anything you don't recognise.
- **Biometric lock:** you can lock your fingerprint, iris and face from being used for authentication.
- **DigiLocker:** review which apps have access, and revoke the ones you no longer use.
- **Never share an OTP** with someone who calls or messages you for it.

**So is the data safe?** These notes explain the design; they aren't a safety guarantee. Good design limits what each company receives. Every place that keeps a copy still has to protect it.

---

## 10. Glossary

| Term | Meaning |
|---|---|
| **UIDAI** | Unique Identification Authority of India, which runs Aadhaar |
| **CIDR** | Central Identities Data Repository: UIDAI's central database |
| **AUA** | Authentication User Agency: the company asking UIDAI to verify you |
| **ASA** | Authentication Service Agency: the licensed gateway to UIDAI |
| **PID block** | Personal Identity Data block: the encrypted packet that carries your OTP |
| **e-KYC** | Electronic Know Your Customer: returns your details, with consent |
| **Virtual ID** | A temporary number you can use in place of your Aadhaar number |
| **URI** | Uniform Resource Identifier: here, the link to a document |
| **OAuth 2.0** | A standard way to give an app limited access without your password |
| **Access token** | The temporary key an app gets through OAuth |

---

## 11. Sources

- UIDAI: [OTP Request API 2.5 (PDF)](https://uidai.gov.in/images/resource/aadhaar_otp_request_api_2_5.pdf) · [e-KYC API 2.5 (PDF)](https://uidai.gov.in/images/resource/aadhaar_ekyc_api_2_5.pdf) · [About authentication](https://uidai.gov.in/en/about-authentication) · [OTP errors advisory (PDF)](https://www.uidai.gov.in/images/10Advisory_regarding_improving_Authentication_success_rate_of_OTP_failures_and_FAQs_on_OTP_related_Error_Codes_0001.pdf)
- DigiLocker: [Requester API v1.12 (PDF)](https://cf-media.api-setu.in/resources/Requester-APISpecification-V1_12.pdf) · [FAQ](https://digilocker.gov.in/web/about/faq) · [About](https://digilocker.gov.in/web/about/about-digilocker)
- Rules: [Aadhaar Authentication Regulations 2021 (TaxGuru copy)](https://taxguru.in/corporate-law/aadhaar-authentication-offline-verification-regulations-2021.html)
- Numbers: [DD News: 231 crore authentications](https://ddnews.gov.in/en/uidai-records-231-crore-aadhaar-authentication-transactions-in-november/) · [Free Press Journal: DigiLocker users](https://www.freepressjournal.in/business/digilocker-crosses-7243-crore-users-umang-records-1166-crore-registrations-govt-informs-rajya-sabha)

UIDAI's 2.5 API documents date from 2018, so some details may have changed since.

---

*Backend Unboxed is an independent educational series and is not affiliated with UIDAI, DigiLocker or any government body.*
