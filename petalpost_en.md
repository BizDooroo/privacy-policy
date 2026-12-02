---
layout: post
title: PetalPost Privacy Policy
---

**Bizdooroo** (the "Developer") discloses below what information **PetalPost** (the "Service") processes and why.

## 1. The Service and how it handles information

The Service turns a photo of a wildflower into an illustrated stamp to collect, or to send as a postcard image. Finding and cropping the flower and the basic flower naming run on the device, and the album, field guide and sent-postcard log are stored only on the device. These features work without an account.

Two features need the server. The app asks you to sign in with Google or Apple only when you use one of them:

- **Ask the post office**: asks the server to name a flower the device could not.
- **Draw my flower**: draws a new stamp picture from your flower (3 a day).

Reporting a picture is also sent from a signed-in account. The Service has no ads, no in-app purchases and no analytics or tracking tools.

## 2. Information processed, purposes and retention

### 2.1 Stored only on the device

| Item | Purpose and storage |
| --- | --- |
| Stamps (picture, postmark date, place name, note, postmark language), my-flower drawing files, field guide records, sent-postcard log, settings | Providing the app. Stored in the app's database and documents folder, never sent to the server, and removed when the app is deleted. Android Auto Backup and iCloud Backup may include them, according to your system settings (cached stamp images and the sign-in session are not backed up). |
| Working copy of the chosen photo, the cropped flower | Making a stamp. A copy with location and other metadata removed is made in the cache and deleted when the stamp is finished or the screen is left. The original photo is never changed or sent. |
| Sign-in session token | Using server features. Kept in the system's secure storage, not backed up, and deleted on sign-out or account deletion. |

### 2.2 Processed on the server (signed-in users)

| Item | Purpose | Retention |
| --- | --- | --- |
| Account key: your sign-in provider's (Google/Apple) user identifier transformed with a secret key (HMAC-SHA256), the provider, sign-up time, session generation | Telling accounts apart | Until the account is deleted |
| Support code (10 random characters) | Finding the account when deletion is requested outside the app | Until the account is deleted |
| Hash of the session token | Keeping you signed in | Up to 90 days after last use, or until sign-out or account deletion |
| Daily usage counts (drawings, asks, species pictures, reports) | Daily limits | 3 days |
| Drawing request record: request id, flower species, state, redraw count, and a 64-bit tag that tells photos apart (computed with a secret key; it holds no photo content and is used only to tell whether two photos are the same) | Letting a drawing whose response was lost be received again without using another daily drawing | 1 day |
| Species the account reported and the reason | Counting one report per species per account | 90 days |
| Deletion marker: an entry holding only a value recomputed from the deleted account key and its expiry | Preventing a same-day delete-and-recreate from resetting the daily limits. An account created again the same day starts with that day's limits used up | Until the next midnight (Korea time) after deletion |
| Hash of the used sign-in token nonce | Preventing reuse of a sign-in token. Holds no account information | Until 5 minutes after the sign-in token expires |
| A reported my-flower drawing (its pixels re-saved as PNG), the reason, the species, the date received | Reviewing reported drawings. Stored without any link to an account, session or photo | Deleted automatically after 30 days |
| Server execution logs (request path, result, error type) | Troubleshooting and operation | 14 days |

- The ID token Google or Apple sends at sign-in (which may contain your email and name) is used only to verify its signature and validity, then discarded. The server never stores or logs your email, name, profile picture, the raw provider user identifier, provider tokens, device identifiers or IP address.
- **Photos sent and pictures drawn**: the cropped flower photo (JPEG up to 768 × 960, no metadata) sent with an ask or a drawing, and the device's top five flower-name guesses sent with an ask, are used only while the request is processed and are not stored on the server. A drawn my-flower picture is returned in the response and not stored on the server (only reported drawings are kept, as above).
- **Species information**: when an ask first confirms a species the app does not have, the name and description the AI wrote from the photo, and a species picture drawn once from that description, are stored on the server as part of the flower catalog. Before the operator reviews it, other users who identify the same species get only its number, colour and picture; after review, every user gets it with its name and description. This information and the per-species report counts contain no photo, account or location and are not linked to any account.
- A signed-in app checks the list of new flower species once a day and downloads species picture files it does not have yet. These requests carry no account information.

## 3. Location

Location permission is used only to prefill the place name on a postmark. The app asks for approximate location while the app is in use (only the approximate-location permission on Android; approximate instead of precise location on iOS), and passes the coordinates to the system's geocoder to get a place name; the system sends the coordinates to the platform's geocoding service (Google on Android, Apple on iOS). The app never sends coordinates to the Developer's server and never stores them; a stamp stores only the place name you confirm, and the last place name you typed is kept in the app's settings for the next stamp. If you deny location permission or turn it off in Settings, you can type the place yourself.

## 4. Processors and transfers abroad

The Service uses the following providers. All of the app's network traffic is encrypted with HTTPS.

| Recipient | Country | Items | When and how | Purpose | Retention |
| --- | --- | --- | --- | --- | --- |
| OpenAI, L.L.C. | United States | Ask: one cropped flower photo and the device's top five flower-name guesses. Draw my flower: one cropped flower photo and the species' name and description. New species picture: no photo, the species' scientific name and description. Each with a pseudonymous identifier recomputed from the account key (`safety_identifier`, for abuse prevention) | When you tap ask or draw, and when a new species is first found, sent from the server (Seoul) to the OpenAI API | Naming the flower, drawing the stamp picture, preventing abuse | Under OpenAI's API data policy (checked December 2026; OpenAI may change it), kept up to 30 days for abuse monitoring and then deleted (unless the law requires longer), and not used for training by default |
| Amazon Web Services | Republic of Korea (Seoul region); the app's server traffic and picture files pass through CloudFront edges worldwide | The server information in 2.2 | While the Service is used | Running the server and storage | As in 2.2 |

- OpenAI may separately keep images suspected of child sexual abuse material for review. See [OpenAI's API data controls](https://developers.openai.com/api/docs/guides/your-data) and [OpenAI enterprise privacy](https://openai.com/enterprise-privacy/).
- Before the first photo is sent, the app shows what is sent, to whom (OpenAI, United States), why and how long it is kept, and sends only after you tap **Send**. If you tap **Don't send** or do not use ask or draw, nothing is transferred abroad, and the on-device features keep working.
- Sign-in is handled by Google or Apple under their own privacy policies. Sending a postcard and saving an image hand the image to the app you choose in the system share sheet, under that app's policy.

## 5. Generative AI

1. The flower pictures on stamps are drawn by AI (OpenAI image models). A species picture is drawn once, when the species is first found, and shared by everyone (those bundled with the app were drawn ahead of time); my-flower pictures are drawn from the photo you send. Every stamp and postcard image from the app carries a mark saying the picture was drawn by AI.
2. Input: only the items in the section 4 table (the cropped flower photo, flower-name candidates, a species' name and description) are sent; never the original photo, notes, places, location or email. The Developer does not store the input; OpenAI's retention is as in section 4.
3. Training: the Developer does not use inputs or results to train AI. OpenAI states in its policy that it does not use API data for training by default.
4. Opting out: if you do not use ask or draw, none of your photos or information is sent to the AI.
5. Reporting: if a picture looks wrong or offensive, use **Report this picture** on the stamp or field guide screen. A species picture reported by several accounts is taken off the public list and reviewed again. Reporting a my-flower drawing also sends that drawing file, which is deleted after 30 days as in 2.2.

## 6. Destruction

Server information past its retention period is deleted automatically by the database's expiry feature and the storage lifecycle rule; expiry may run up to a few days late depending on the system. Server data has no separate backups or earlier versions, so deleted data cannot be brought back.

## 7. Account deletion and your rights

1. **In the app**: Settings > Delete account immediately deletes the account key, support code, sessions, usage records, drawing request records and report records on the server. For an Apple account, the app also revokes the Sign in with Apple link; if that fails, the app explains how to remove it in Apple's settings. The stamps, field guide and sent postcards on the device stay, and are removed when the app is deleted.
2. **By email**: if you cannot use the app, send the **support code** shown in Settings to the email below. We find the account by that code, delete it and tell you the result.
3. What remains after deletion: the deletion marker for a same-day sign-up (2.2, until the next midnight); sign-in nonce hashes with no account data (until 5 minutes after the token expires); species information and per-species report counts, which are not linked to the account (2.2); reported my-flower drawings already kept (not linked to the account, so account deletion cannot find them; deleted automatically 30 days after receipt); server execution logs for 14 days; OpenAI's abuse-monitoring copies (up to 30 days).
4. You may ask to access, correct, delete or stop the processing of your personal information. The server does not store your email or name, so include your support code. We confirm the request and reply with the result or the reason it cannot be done.

## 8. Children under 14

Only people aged 14 or older can sign up (sign in), and the sign-in screen says so. Features that need no account work only on the device, regardless of age.

## 9. Security measures

- Communication with the server is encrypted with HTTPS.
- Accounts are told apart only by a value transformed with a secret key instead of the raw provider identifier; the secret key is kept in AWS's encrypted parameter store.
- Access to server data and logs is limited to the Developer's AWS account. Reported my-flower drawings are not served at any public address.
- A photo sent to the server is cropped to the flower on the device with its metadata removed, and the server checks its format again.

## 10. Privacy officer and contact

- Privacy Officer: Jiyeon Jang (장지연), Representative (Developer)
- Operator: Bizdooroo (비즈두루)
- Email: bizdooroo@gmail.com
- Support website: <https://hoppipolla.me>

For privacy complaints you can also contact the Personal Information Infringement Report Center (privacy.kisa.or.kr, 118 in Korea) or the Personal Information Dispute Mediation Committee (www.kopico.go.kr, 1833-6972).

## 11. Changes

Important changes, such as to the items processed or their purposes, will be announced in advance on this page and on the linked screens of the app.

- First published and effective: December 2, 2026
