# Aesthetic Studio — Public Project Information

This repository contains public-facing product information and privacy documentation for **Aesthetic Studio** and its standalone **Asset Source Finder** utility.

It is intentionally separate from the application source repository. The application source code and internal development history are not published here.

## About the project

Aesthetic Studio is an independent, local-first desktop software project for creative video production. Its planned workflow combines user-provided visual media, music and text into configurable video timelines.

**Asset Source Finder** is a separate desktop utility within the project. It helps a user investigate possible higher-resolution or alternative sources for visual assets. It accepts Pinterest Pin URLs and direct public media URLs, can query the official Pinterest API when the user supplies an access token, and can optionally use Google Lens through SerpApi to discover visually similar image sources. The user chooses whether to download a candidate; selected files are saved to the user's computer.

The tool is intended for individual creative research. It does not publish Pins, create or modify Pinterest content, automate Pinterest engagement, or act on a Pinterest account beyond the read request described here.

## Important status and limitations

- This is an independent project. It is not affiliated with, endorsed by, or sponsored by Pinterest, Google or SerpApi.
- Pinterest API access is subject to Pinterest's approval, granted scopes, developer terms and policies.
- The current Asset Source Finder implementation accepts a Pinterest access token supplied by the user (for example, through an environment variable or the application's password-masked field). It does **not** currently implement an interactive Pinterest OAuth authorization and token-refresh flow.
- Reverse-image search is optional and is performed by SerpApi. A visual match is a discovery lead, not proof of original authorship, ownership or licensing.
- The tool does not currently establish copyright ownership or grant permission to reuse downloaded material.
- The developer has not represented that every possible use of API-returned material or locally downloaded media is approved by Pinterest. Users must follow Pinterest's current terms and applicable copyright and privacy laws.

## Privacy and data handling

- [Privacy Policy](PRIVACY.md)
- [Data Handling and External Services](DATA_HANDLING.md)
- [Contact](CONTACT.md)

## Official provider documentation

- [Pinterest Developer Guidelines](https://policy.pinterest.com/en/developer-guidelines)
- [Pinterest Developer and API Terms](https://developers.pinterest.com/terms/)
- [Pinterest API documentation](https://developers.pinterest.com/docs/api/v5/)
- [SerpApi Google Lens documentation](https://serpapi.com/google-lens-api)
- [SerpApi privacy policy](https://serpapi.com/privacy)

## Project source

The application source repository is maintained separately and is not published as part of this documentation repository.
