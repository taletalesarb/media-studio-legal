# Privacy Policy — MediaStudio Publisher

**Effective Date:** December 30, 2026

## 1. Introduction
This Privacy Policy explains how MediaStudio Publisher ("the App") accesses, uses, stores, and protects information obtained through the TikTok API when an authorized TikTok account is connected.

## 2. Information We Access
The App requests only the minimum OAuth2 scopes necessary to operate automated video scheduling and publishing:
- **`user.info.basic`**: Used solely to verify and distinguish connected channel accounts during setup and publishing.
- **`video.upload` / `video.publish`**: Used solely to transfer video files and publishing metadata initiated by the authorized channel operator.

The App does not collect private messages, payment data, contacts, location data, or browsing history from TikTok accounts.

## 3. How Information Is Used
Information and OAuth tokens obtained from TikTok are used strictly to:
- Authenticate publishing requests to the specific TikTok account chosen by the operator.
- Upload and publish operator-approved video files and captions.
- Record publishing status receipts (such as upload success or error states) within internal operational logs.

## 4. Data Storage and Security
OAuth access and refresh tokens are stored solely within the operator's private, self-hosted automation environment (n8n) protected by access controls. Tokens and account data are never exposed in public repositories.

## 5. Data Sharing and Third Parties
We **do not** sell, rent, trade, or share any TikTok user data, metadata, or OAuth tokens with third-party advertisers, data brokers, or external organizations. Data is transmitted directly between the operator's self-hosted automation instance and TikTok's official API endpoints.

## 6. Data Retention and Deletion
OAuth credentials and publishing metadata are retained only for as long as the TikTok account remains actively connected to the App. When an account is disconnected or access is revoked, the corresponding OAuth credentials are deleted from the automation instance.

## 7. Revoking Access
Account owners may revoke the App's permissions at any time inside TikTok under **Settings and privacy → Security and permissions → Apps and services permissions** (or the equivalent connected-apps menu in their TikTok version).

## 8. Changes to This Policy
This Privacy Policy may be updated from time to time to reflect changes in internal operations or TikTok developer policies. Revisions will be posted at this URL with an updated effective date.

## 9. Contact
For privacy inquiries or data-deletion requests, please contact the MediaStudio Publisher administrator via the issue tracker on this repository: https://github.com/taletalesarb/media-studio-legal/issues
