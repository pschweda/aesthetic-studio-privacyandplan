# Data Handling and External Services

**Last updated: 8 December 2026**

This page supplements the [Privacy Policy](PRIVACY.md) with a technical description of the current Asset Source Finder implementation.

## Processing overview

| User action | Information processed | Recipient / location |
|---|---|---|
| Enter a Pinterest Pin URL | Pin URL and extracted Pin identifier | Local application; Pinterest API when a token is supplied |
| Retrieve Pin metadata | Pin identifier and Bearer access token | Pinterest API |
| Run optional reverse-image search | Image URL and SerpApi key | SerpApi over HTTPS |
| Inspect or download a direct candidate | Candidate media URL | The relevant media host |
| Download a selected candidate | Selected media bytes | User's local download folder |

## Credentials

- Pinterest access token: supplied by the user, either through the PINTEREST_ACCESS_TOKEN environment variable or the password-masked application field. The current client sends it as a Bearer token to the Pinterest API.
- SerpApi key: supplied by the user, either through the SERPAPI_API_KEY environment variable or the password-masked application field. The current SerpApi client sends it as an HTTPS request parameter.
- The application does not ask users to provide their Pinterest password or session cookies.
- The current application code does not implement a dedicated encrypted credential vault or an interactive OAuth flow.

Never commit credentials to Git or paste them into public issues, pull requests or screenshots.

## Pinterest integration status

The current implementation calls the official Pinterest API endpoint to retrieve a Pin by identifier and extracts media candidates from the API response. It does not scrape Pinterest web pages.

The current application uses a user-supplied access token. It does not yet demonstrate a complete interactive OAuth authorization and token-refresh flow. This is an important limitation for any broader distribution or Pinterest access-tier review.

Pinterest's Developer Guidelines state that developers must not use unauthorized automated scraping and generally must not store information obtained through Pinterest Materials except where Pinterest's terms expressly allow it. The current utility can download a media candidate to the user's local computer. Whether that particular use and retention is permitted must be assessed against Pinterest's current terms and the permissions granted to the app. This repository does not claim that Pinterest has approved it.

## Reverse-image search

When configured, the application passes a publicly reachable image URL to SerpApi's Google Lens endpoint. The current implementation does not upload a folder of local images. SerpApi's terms and privacy practices apply to its processing of the submitted URL and request.

Reverse-image results can be incomplete or incorrect. A match does not establish that the candidate is the original source or that the user has permission to reuse it.

## Downloads and local files

Selected candidates are downloaded to the local path:

.local/source-finder/downloads

The downloader applies a maximum file-size limit, validates public destinations and redirects, and avoids overwriting existing files. The application does not automatically publish the files or send them to the project maintainer.

## Provider references

- [Pinterest Developer Guidelines](https://policy.pinterest.com/en/developer-guidelines)
- [Pinterest Developer and API Terms](https://developers.pinterest.com/terms/)
- [Pinterest API documentation](https://developers.pinterest.com/docs/api/v5/)
- [SerpApi Google Lens API](https://serpapi.com/google-lens-api)
- [SerpApi Privacy Policy](https://serpapi.com/privacy)
