# Privacy Policy — PSetteGames

**Last Updated:** December 29, 2026  
**Operator / Brand:** PSetteGames  
**Repository / Website:** https://paulosette07.github.io/psettegames/

---

## 1. Overview

This Privacy Policy explains how **PSetteGames** handles data when connecting to third-party social media APIs (**YouTube Data API**, **TikTok Content Posting API**, and **Instagram Graph API**) to prepare, schedule, and publish short-form gaming videos.

PSetteGames is a **self-hosted / locally operated** creator publishing tool used solely to manage the operator's own authorized social media channels. We do **not** sell, rent, or trade personal data to third parties.

## 2. Information We Access and Process

When an account owner explicitly authorizes an integration via official OAuth 2.0 flows, the Service processes only the minimum data necessary to perform the requested publishing actions:

- **OAuth Tokens & Channel Identifiers**: Access tokens, refresh tokens, and basic channel/profile identifiers (`channel ID`, `username`, `profile name`) required to authenticate API requests.
- **Content & Metadata Provided by the User**: Video files, titles, captions, hashtags, visibility settings, thumbnails, and scheduling timestamps supplied locally by the account owner for publication.
- **Publishing Status Logs**: Local records (such as file hash, target platform, remote post ID, status, and timestamp) stored locally to prevent duplicate uploads.

## 3. How We Use Information

Data is used strictly for:
1. Authenticating with YouTube, TikTok, and Instagram official APIs on behalf of the authorized account owner;
2. Uploading, drafting, scheduling, or publishing video content explicitly approved by the user;
3. Maintaining local publishing history and preventing accidental duplicate posts.

We do **not** use API data for advertising, profiling, data brokerage, or training third-party AI models.

## 4. Data Storage & Security

- All OAuth tokens, environment variables, media assets, and publishing history databases are stored **locally** on the operator's private infrastructure/device.
- Sensitive credentials are excluded from public version control (`.gitignore`) and are never intentionally shared with unauthorized parties.
- Network requests to Google/YouTube, TikTok, and Meta/Instagram APIs are transmitted exclusively over encrypted HTTPS/TLS connections.

## 5. Third-Party Services & API Disclosures

- **Google / YouTube API Services**: PSetteGames's use and transfer of information received from Google APIs adheres to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements. See also the [Google Privacy Policy](https://policies.google.com/privacy).
- **TikTok API**: Data accessed through TikTok's Content Posting API is used exclusively to upload or publish user-approved videos in accordance with the [TikTok Privacy Policy](https://www.tiktok.com/legal/privacy-policy).
- **Instagram / Meta Graph API**: Data accessed through Meta's Graph API is used exclusively to publish user-approved Reels/posts in accordance with the [Meta Privacy Policy](https://www.facebook.com/privacy/policy/).

## 6. Data Retention & Deletion / Revocation

- Local tokens and publishing logs are retained only for as long as the operator uses the Service and can be deleted at any time by removing the local configuration/database files.
- You may revoke the Service's access to your social media accounts at any time through each platform's security settings:
  - **Google / YouTube**: https://myaccount.google.com/permissions
  - **TikTok**: TikTok App → Settings and privacy → Security and permissions → Apps and services permissions
  - **Instagram / Meta**: Instagram / Facebook Settings → Apps and Websites

## 7. Children's Privacy

The Service is not directed to children under 13 (or the applicable age of digital consent in your jurisdiction), and we do not knowingly collect personal information from children.

## 8. Changes to This Privacy Policy

We may update this Privacy Policy periodically. Any updates will be published at this URL with an updated "Last Updated" date.

## 9. Contact

For privacy questions or data deletion requests, please contact the maintainer via the official repository:  
https://github.com/paulosette07/psettegames
