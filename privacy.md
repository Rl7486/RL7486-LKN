# Privacy Policy - RL7486-LKN

**Effective Date**: March 12, 2026

## Overview

RL7486-LKN is a personal LinkedIn management tool. This privacy policy describes how we handle your data.

## Data Collection

This application:
- Authenticates with LinkedIn via OAuth 2.0
- Reads your public LinkedIn posts and comments
- Stores your authentication tokens securely (encrypted)
- Does NOT share your data with third parties
- Does NOT sell your information

## Data Storage

- All data is stored **locally on your machine**
- LinkedIn access tokens are encrypted using industry-standard encryption (Fernet)
- No cloud storage is used
- You maintain full control of your data

## API Usage

This application uses the official LinkedIn API with the following scopes:
- `openid` - Basic authentication
- `profile` - Your LinkedIn profile information
- `email` - Your email address
- `w_member_social` - Post creation and comment capabilities
- `r_member_social` - Read your posts and comments

## Third-Party Services

- **LinkedIn**: We use the official LinkedIn API for data retrieval and posting
- **Anthropic (Claude API)**: Optional AI suggestions are processed through Anthropic's API (your content may be processed by Claude, subject to Anthropic's own privacy policy)

## Data Deletion

Since this is a personal tool:
- You can delete all data at any time
- Simply delete the local database file
- Revoking LinkedIn token access removes API permissions

## Changes to This Policy

We may update this policy as needed. Any changes will be posted to this page.

## Contact

This is a personal project. For questions, contact the developer directly.

---

**This application is provided as-is for personal use only.**
