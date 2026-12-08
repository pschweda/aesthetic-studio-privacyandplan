# Privacy Policy

**Last updated: 8 December 2026**

This policy explains how the independently developed Aesthetic Studio project and its Asset Source Finder desktop utility handle information when the software is used.

Aesthetic Studio is a local-first desktop project. The Asset Source Finder is currently an individually operated development tool, not a hosted online service. This policy describes the current implementation and should be updated before the software is distributed more broadly or its data flows change.

## 1. Who is responsible

The project is maintained independently by the GitHub user **@pschweda**. It is not affiliated with or endorsed by Pinterest, Google or SerpApi.

For privacy questions or requests, use the contact route described in [CONTACT.md](CONTACT.md). Do not include API keys, access tokens, passwords or other secrets in public messages.

## 2. Information processed by the application

Depending on the features the user chooses, the application may process:

- Pinterest Pin URLs and Pin identifiers entered by the user.
- Direct public image, GIF or video URLs entered by the user.
- Media metadata returned by a provider, such as a title, media URL, reported dimensions and source-page URL.
- An optional Pinterest API access token supplied by the user.
- An optional SerpApi API key supplied by the user.
- Media files the user explicitly selects for download.

The application does not ask for a Pinterest password, Pinterest session cookie, or Google account password.

## 3. Where processing takes place

The desktop application runs on the user's computer. Pin links, candidate results and credentials are handled by the local application while it is running.

The current implementation does not include a project-operated backend account, user registration, analytics service or telemetry endpoint. It does not intentionally upload the user's local media library or Aesthetic Studio project files to the project maintainer.

Credentials can be supplied through local environment variables or the application's credential fields. The application code does not provide a dedicated encrypted credential vault. Users should protect their computer and environment variables, avoid sharing screenshots containing credentials, and never commit credentials to source control.

## 4. External services and information sent to them

Some features require requests to services operated by other providers:

### Pinterest

When a user submits a Pinterest Pin URL and provides an access token, the application sends a request to the official Pinterest API. The request includes the Pin identifier and the access token as a Bearer authorization credential. Pinterest receives the request and processes it under its own terms and privacy policy.

The current application uses the supplied token for a read request. It does not implement an interactive OAuth sign-in or token-refresh flow at this time.

### SerpApi / Google Lens

If the user configures SerpApi and reverse-image search is used, the application sends the image URL being searched and the SerpApi key to SerpApi over HTTPS. SerpApi processes the request and may obtain visual-search results from its providers. The image itself is referenced by URL; the application does not upload the user's entire local media library.

SerpApi is an independent third party. Its own terms, privacy policy, pricing and retention practices apply.

### Media hosts and source websites

When a user previews or downloads a candidate, the application may make a direct HTTPS request to the host serving that media. That host may receive ordinary connection information such as the user's IP address, request headers and requested URL. The host's own privacy practices apply.

## 5. Local downloads

When the user explicitly chooses a candidate, the application downloads it to a local folder (by default, .local/source-finder/downloads). The application does not automatically publish downloaded files or send them to the project maintainer.

Downloaded files remain on the user's computer until the user moves or deletes them. The application does not currently provide a central retention schedule or automatic deletion service for these files.

Users are responsible for ensuring they have the rights and permissions required to download, store, edit and publish any media they select.

## 6. Retention and deletion

The project maintainer does not operate a central database for this desktop utility and does not receive a routine copy of the user's submitted URLs, credentials, search results or downloaded files.

Information may remain:
- In the user's local environment variables or terminal/session configuration, if the user configured credentials there.
- In the user's local download folder, until the user deletes the files.
- In systems operated by Pinterest, SerpApi or media-hosting websites, according to those providers' own policies and retention practices.

To remove locally downloaded files, the user must delete them from the local download folder. To revoke a Pinterest token or SerpApi key, use the relevant provider's account settings.

## 7. Security

The application uses HTTPS for its Pinterest API, SerpApi and supported media requests. It includes URL validation and download-size safeguards for media downloads. These measures reduce certain risks but do not guarantee that every external source or file is safe.

The application does not currently provide a dedicated encrypted secrets vault. Users should treat API credentials as confidential and rotate them if they may have been exposed.

## 8. Children's privacy

The project is not designed for children under 13 and is not intended to knowingly collect personal information from children.

## 9. Changes to this policy

This policy may be updated when application functionality, external providers or data handling changes. The date at the top indicates the latest revision.

## 10. Contact

For privacy questions or requests, see [CONTACT.md](CONTACT.md). Please do not post API credentials, access tokens or sensitive personal information in public issue reports.

## 11. Important third-party terms

Use of Pinterest API materials is subject to Pinterest's current Developer Guidelines and Developer and API Terms. Use of SerpApi is subject to SerpApi's terms and privacy policy. This policy does not replace those providers' policies and does not imply that Pinterest has approved the application's current workflow.
