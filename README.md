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

**Status: build 0.2.0 (7) is Waiting for Review.** Apple has finished processing the build, and it has been submitted for external TestFlight beta review. It includes an offline demo that works without a GLPI server or account. The invitation link is configured for up to **50 testers**, but installation is not available until Apple approves the external build.

## Requirements

- An iPhone or iPad running iOS/iPadOS 17 or later, with Apple's TestFlight app installed.
- For your own data: access authorised by your administrator to a GLPI server with the legacy REST API (`apirest.php`) enabled and a trusted HTTPS certificate.
- For your own data: your own GLPI credentials and appropriate profile/entity permissions. Joining TestFlight does not create a GLPI account.
- A GitHub account to open or comment on issues. You can also send feedback through TestFlight.

**No GLPI server is needed to explore offline demo mode.** On the connection screen choose **Try offline demo** (Slovak: **Vyskúšať demo bez servera**). Sample changes stay in memory and are discarded when you exit.

Compatibility with every GLPI version and configuration has not been verified. Include your exact GLPI version in reports. Optional application-access features require additional server integration. Remote push is currently limited to the developer's configured GLPI installation and is hidden when connected to your own server. In-app notifications can still track changes while Binvo is open.

## Getting started

1. Install Apple's TestFlight app, open the invitation above, and accept it once an approved external build becomes available.
2. Install Binvo and choose **Try offline demo** to explore synthetic data without signing in. Alternatively, connect to a GLPI server you are authorised to use. Ask your GLPI administrator for the API URL and authentication setup; do not post credentials here.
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

Include the Binvo version and build from TestFlight, device model, iOS/iPadOS version, GLPI version (or **offline demo**), reproduction steps and expected/actual behaviour. Include the relevant permissions without sharing personal or internal profile names. Screenshots are optional and must be redacted.

Public issues are visible to everyone. Never upload passwords, API/session tokens, licence keys, internal server addresses, personal information or unredacted business data. For sensitive problems and crash feedback, use **TestFlight → Binvo → Send Beta Feedback**. See [SECURITY.md](SECURITY.md).

Maintainers will ask for missing details, confirm reproducible problems and identify the TestFlight build containing a fix. TestFlight feedback is reviewed separately; it is not automatically copied into GitHub Issues.

Each TestFlight build expires after at most 90 days. Keep TestFlight installed and update Binvo when a new beta becomes available.
