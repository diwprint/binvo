# Binvo community beta

Public feedback tracker for **Binvo**, an independent iPhone and iPad client compatible with GLPI. This repository contains testing instructions and issue forms. The application source code is maintained separately.

Binvo is an unofficial independent client. It is not published, endorsed or supported by Teclib.

- [Report a bug](https://github.com/diwprint/binvo/issues/new?template=01-bug-report.yml)
- [Suggest a feature](https://github.com/diwprint/binvo/issues/new?template=02-feature-request.yml)
- [Search existing reports](https://github.com/diwprint/binvo/issues)
- [How to give feedback](CONTRIBUTING.md)

## Beta availability

The community beta is limited to **50 testers**.

**[Join the Binvo beta on TestFlight](https://testflight.apple.com/join/4TQ1R4Dr)**

**Status: awaiting Apple processing and external beta review.** The invitation link has been created, but there is no approved external build available for installation yet. Build **0.2.0 (6)** is processing in App Store Connect. Installation will become available after processing and Apple's beta review are complete.

## Requirements

- An iPhone or iPad running iOS/iPadOS 17 or later, with Apple's TestFlight app installed.
- Access authorised by your administrator to a GLPI server with the legacy REST API (`apirest.php`) enabled and a trusted HTTPS certificate.
- Your own GLPI credentials and appropriate profile/entity permissions. Joining TestFlight does not create a GLPI account.
- A GitHub account to open or comment on issues. You can also send feedback through TestFlight.

Compatibility with every GLPI version and configuration has not been verified. Include your exact GLPI version in reports. Optional application-access features require additional server integration. Remote push is currently limited to the developer's configured GLPI installation and is hidden when connected to your own server. In-app notifications can still track changes while Binvo is open.

## Getting started

1. Install Apple's TestFlight app, open the invitation above, and accept it once an approved external build becomes available.
2. Install Binvo and connect to a GLPI server you are authorised to use. Ask your GLPI administrator for the API URL and authentication setup; do not post credentials here.
3. Start with reading and searching. Test write operations on dedicated test records with your administrator's approval: actions may change data on the connected server.
4. Search existing GitHub Issues before reporting a problem. Open one issue per problem using the bug report form. English and Slovak reports are welcome.

## Suggested checks

- Sign in, switch entity where permitted, sign out and reconnect.
- Search and filter assets, open their details, and scan a QR code or barcode.
- Browse software and licences; check how restricted actions are presented.
- Open ticket lists and details; on test records, try creating a ticket and adding a reply.
- Check iPad portrait/landscape layouts, larger text, and light/dark appearance.
- Check offline reading and reconnecting; record the exact steps if data looks stale.

## Useful reports

Include the Binvo version and build from TestFlight, device model, iOS/iPadOS version, GLPI version, reproduction steps and expected/actual behaviour. Include the relevant permissions without sharing personal or internal profile names. Screenshots are optional and must be redacted.

Public issues are visible to everyone. Never upload passwords, API/session tokens, licence keys, internal server addresses, personal information or unredacted business data. For sensitive problems and crash feedback, use **TestFlight → Binvo → Send Beta Feedback**. See [SECURITY.md](SECURITY.md).

Maintainers will ask for missing details, confirm reproducible problems and identify the TestFlight build containing a fix. TestFlight feedback is reviewed separately; it is not automatically copied into GitHub Issues.

Each TestFlight build expires after at most 90 days. Keep TestFlight installed and update Binvo when a new beta becomes available.
