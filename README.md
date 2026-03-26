# Privacy Policy

**Effective Date:** March 25, 2026
**Last Updated:** March 25, 2026

## Overview

eBay Lister ("Application") is a personal tool designed to automate listing creation from Amazon to eBay. This privacy policy explains what data is collected, how it is used, and how it is protected.

## Data We Collect

The Application collects the following data:

- **Amazon Product Data** — URLs, titles, descriptions, prices, and images scraped from Amazon product pages
- **eBay Account Credentials** — API tokens and OAuth credentials you provide to connect your eBay account
- **Listing Drafts** — Product information, pricing, descriptions, and images created while using the Application
- **Claude API Requests** — Product data sent to Anthropic's Claude API for AI-generated listing descriptions

## How We Use Your Data

Your data is used exclusively to:

- Retrieve product information from Amazon
- Generate listing descriptions via the Claude API
- Create and publish listings to your eBay seller account
- Store draft listings locally on your device between sessions

We do not sell, share, or transmit your data to any party other than the third-party services listed below, and only as required to operate the Application.

## Third-Party Services

This Application integrates with the following services:

| Service | Purpose | Privacy Policy |
|---|---|---|
| Amazon | Product data retrieval | https://www.amazon.com/gp/help/customer/display.html?nodeId=GX7NJQ4ZB8MHVV7J |
| eBay | Listing creation and publishing | https://www.ebayinc.com/company/privacy-notice/ |
| Anthropic (Claude) | AI-generated listing descriptions | https://www.anthropic.com/privacy |

## Data Storage

- **Local only** — All listing drafts, configuration, and cached data are stored on your local device
- **API credentials** — Stored in a local `.env` file; never uploaded or shared
- **Images** — Temporarily cached locally during the listing process and deleted after upload to eBay

## Data Retention

You have full control over data retention. All locally stored data (drafts, images, configuration) can be deleted by you at any time. The Application does not store data on remote servers.

## Your Rights

You have full control over:

- What data you provide to the Application
- Your eBay and Amazon account credentials (managed directly in your accounts)
- Deletion of any locally stored drafts or cached files

## Data Security

- Your credentials are stored locally and are only transmitted to eBay and Amazon as required by their APIs
- The Application does not collect analytics, telemetry, or usage data
- No advertising or tracking of any kind

## Contact

For questions about this privacy policy, please open an issue at:
https://github.com/quickcheapeasy/ebay-lister/issues

## Changes to This Policy

This policy may be updated to reflect changes in how the Application operates. Changes will be posted here with an updated effective date.
