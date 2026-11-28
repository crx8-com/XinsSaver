# Privacy Policy — XinsSaver

**Effective Date:** November 28, 2026

XinsSaver ("the Extension") is a privacy-first, ad-free, open-source browser extension for saving media from X (Twitter), Instagram, and Threads.

## 1. Data Collection
**We do not collect, store, sell, or transmit any personal user data.**
- No account registration or sign-in is required.
- No analytics, telemetry, cookies, or browsing history are collected or sent to any external server.
- All extension preferences (per-platform toggles and local downloaded post ID markers) are stored exclusively in your browser's local storage (`chrome.storage.local`).

## 2. Permissions Usage
- **`downloads`**: Used solely to save user-selected media files into local folders when you explicitly click a download button.
- **`storage`**: Used solely to persist your extension toggles and local download history checkmarks on your device.
- **`host_permissions`**: Restricted strictly to X (`x.com`, `twitter.com`), Instagram (`instagram.com`), Threads (`threads.com`, `threads.net`), and their media CDNs to inject download controls and fetch requested media files.

## 3. Third-Party Services
For X (Twitter) posts, when you click download, the extension queries the public FixTweet (`api.fxtwitter.com`) metadata endpoint using only the public post ID to resolve direct media URLs. No user credentials, cookies, or personal identifiers are sent.

## 4. Contact & Support
If you have any questions about this Privacy Policy, please open an issue at:
https://github.com/crx8-com/XinsSaver/issues
