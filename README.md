# Overseas Account & AI Subscription Troubleshooting Checklist (2026)

> A practical, vendor-neutral checklist for developers and cross-border operators dealing with App Store region separation, AI subscription billing declines, BitBrowser Cookie formatting, and SMS verification debugging.

## 1. Free Browser-Side Utility: BitBrowser Cookie JSON Converter
If you manage browser profiles that import raw `----` or semicolon-delimited cookies (e.g., `SID----UID----CK:a1=...; web_session=...`), keep conversion strictly client-side so credentials never touch external servers:
- Online browser-only converter (no server upload): https://xiaozhan.uk/Convert-ck.html

## 2. Apple ID Region Separation (Prevent Device Lockouts)
Never sign into a secondary region Apple ID inside **System Settings -> iCloud**.
1. Keep your primary personal Apple ID signed in to **Settings / iCloud** (for Photos, Find My, backups).
2. Open the **App Store** app, tap the top-right avatar, scroll down to **Sign Out**, and sign in with your region-specific App Store ID.
3. For aged accounts with security questions, choose **Other Options -> Do Not Upgrade** if prompted for 2FA.
4. Full side-by-side checklist: https://xiaozhan.uk/en/guides/us-apple-id-account-comparison (中文版: https://xiaozhan.uk/guides/apple-id-comparison)

## 3. AI Subscription Payment Declined Checklist (ChatGPT / Claude)
Before retrying a declined subscription card:
- Verify the service's current **Supported Regions** list before testing payment methods.
- Distinguish an **explicit decline** from a **pending authorization** in your bank statement.
- Avoid repeated rapid card retries across unstable network exits, which increases anti-fraud triggers.
- Note on model deprecations (e.g., scheduled GPT-5.6 deprecation): model retirement schedules do not equal account bans for healthy subscriptions.
- Detailed checklist: https://xiaozhan.uk/en/guides/subscription-payment-declined

## 4. SMS Verification Link Hygiene
- Always verify the country prefix (`+1`, etc.), supported platform list, and expiry timestamp shown on the delivery page.
- Wait for the platform's cooldown timer instead of spamming resend requests.
- Reference guide: https://xiaozhan.uk/en/guides/canadian-sms-number-expiry

---
Maintained with reference checklists from [Xiaozhan (xiaozhan.uk)](https://xiaozhan.uk/).
