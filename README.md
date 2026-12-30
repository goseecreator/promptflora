# PromptFlora

PromptFlora is a private prototype for a living gift ecosystem. The recovered application includes the original landing page, Give / Receive / Observe paths, project portals, Firebase authentication and Firestore, gift history, and the PromptFlora gifting ceremony.

The code can generate a Lightning invoice through BTCPay Server and record the pending gift in Firestore. Do not enable real payments or publish the site until the environment, security, legal language, and payment flow have been reviewed.

## Local setup

Requirements: Node.js 20+ and access to the Firebase and BTCPay projects used by PromptFlora.

```bash
npm install
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`.

Populate `.env.local` with the Firebase web configuration, Firebase Admin credentials, and BTCPay credentials. Never commit `.env.local`, private keys, BTCPay API keys, or email credentials.

## Production check

```bash
npm run build
npm start
```

The recovered source currently builds successfully with `npm run build` when dependencies are installed. A local build does not prove that Firebase, Firestore rules, BTCPay, authentication, or payment settlement are configured correctly.

## Main flows

- `/` — landing page with Give, Receive, and Observe entry points
- `/projects/promptflora` — PromptFlora gift ceremony and recent gift stream
- `/receive` — recipient wallet/portal setup
- `/dashboard` — authenticated user dashboard
- `/api/gift` — server-side BTCPay invoice creation and Firestore gift record
- `/api/get-seed-gifts` — recent gift stream data

## Before deployment

1. Revoke any credential that has ever appeared in the repository history, especially the legacy Gmail app password.
2. Configure secrets in the hosting provider rather than in GitHub.
3. Review Firebase Authentication, Firestore rules, BTCPay webhooks/settlement handling, rate limiting, privacy, accessibility, tax, and financial-services language.
4. Test with a sandbox or zero-value substitute before enabling a real Lightning payment.

The original archived source is preserved separately in Git history for reference; the active recovery branch removes the legacy Firebase function files from the working application.
