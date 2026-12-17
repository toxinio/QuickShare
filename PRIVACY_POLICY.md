# QuickShare Privacy Policy

**Last updated: December 18, 2026**

QuickShare (the "App") is an open source Android app developed by Tikhon Osipov ("we", "us", or "our"). The App helps you save, organize, and share text content on your device. The source code is available on GitHub under the Apache License 2.0, and the App is distributed through Google Play.

This Privacy Policy explains what information the App processes, why it is processed, who receives it, and the choices and rights you have. It applies to the App only, not to other apps or websites you may open or share content with.

**In short:** QuickShare does not require an account, and the notes you save are stored only on your device. To understand how the App is used, diagnose crashes, and send informational notifications, the App uses Google Firebase services: Firebase Analytics, Firebase Crashlytics, and Firebase Cloud Messaging. Those services involve data being sent to Google, as described below. We do not sell your personal information or use it for advertising.

## 1. Information stored on your device

When you use QuickShare, the following information is stored locally in the App's private storage on your device:

- The text you share into the App or enter in it, along with its title, description, and tags.
- Dates and times associated with your notes and other metadata needed to display and organize them.
- App settings and local preferences, including a record of whether we have already asked for notification permission.
- Data needed for the App's export and import features.

We do not operate a server that receives or stores your notes. We do not have access to the content you save in the App, and we do not collect your name, email address, contacts, or precise location to let you use it.

**Sharing content into QuickShare.** When you share text from another app into QuickShare, that app passes the content to QuickShare. The other app's own privacy practices apply to its handling of that content before it reaches us.

**Export and import.** QuickShare can export your notes to a JSON file and import such a file later. The exported file contains your notes and is saved wherever you choose using Android's file picker. We do not receive the file. If you store it in cloud storage or send it to someone, the privacy practices of that storage provider or recipient apply.

**Android backups.** QuickShare allows Android's automatic backup feature. If you have enabled backup for your device, Android may back up the App's local data to your Google account. This backup is controlled by your Android and Google settings and is handled by Google under its own privacy policy.

## 2. Firebase and information collected automatically

We use Firebase, a platform provided by Google LLC and its affiliates (including Google Ireland Limited where applicable), to operate parts of the App. Google processes Firebase data on our behalf as a service provider/processor under its applicable data processing terms, including the [Firebase Data Processing and Security Terms](https://firebase.google.com/terms/data-processing-terms). Its processing is also described in [Google's Privacy Policy](https://policies.google.com/privacy).

Firebase services use identifiers such as the Firebase installation ID to distinguish app installations. These identifiers do not directly identify you by name, but they may be linked to your device or app installation.

| Firebase service | What we use it for | Main information involved |
| --- | --- | --- |
| Firebase Analytics (Google Analytics for Firebase) | Understanding how the App is used so we can improve it | App usage and interaction events, app-instance and advertising identifiers, device and app information, approximate location derived from IP address |
| Firebase Crashlytics | Diagnosing crashes and fixing bugs | Crash reports, stack traces, device and app state, crash and installation identifiers |
| Firebase Cloud Messaging (FCM) | Delivering informational announcements | Firebase installation ID, app and device information, message delivery data |

The details are described in the following sections.

### 2.1 Firebase Analytics (Google Analytics for Firebase)

Firebase Analytics is the analytics service built on Google Analytics. The SDK automatically collects information such as:

- **Identifiers:** a randomly generated Firebase installation ID (also referred to as the app-instance ID), a session identifier, and the Android advertising identifier (advertising ID), unless you have limited its use as described below.
- **Device and app information:** device model, operating system version, language and region, app version, screen and device characteristics, IP address, and approximate location derived from your IP address.
- **Usage information:** for example, first opens, sessions, app updates, user engagement, and the custom events described below.

We also log the following custom events through Firebase Analytics:

- Whether a note export or import succeeded or failed, whether it was cancelled, the number of conflicting records found during an import, and the reason for a cancellation.
- Whether a database upgrade (migration) succeeded or failed, together with the old and new database schema version numbers.
- Events related to the in-app update flow, such as an update being available, started, cancelled, downloaded, or failing, along with the available version code and, for failures, an error code.
- When you tap a notification that opens a Google Play page, the notification's title, the notification's text, and the package name of the Google Play page that was opened.

These custom events do not include the text of your notes, their titles, descriptions, tags, or the contents of exported files. The notification title and text in the last event are announcement content written by us, not content you created.

The Android advertising ID is collected by the Analytics SDK by default. We do not show ads in QuickShare and do not use the advertising ID to personalize advertising. You can limit this collection through your Android settings; see Section 8. We do not set a User-ID in Firebase Analytics and do not link Analytics data to your notes.

Firebase Analytics data helps us understand which features are used, how reliably they work, and how to improve the App. We see reports and event data in the Firebase/Google Analytics console. Google's description of the data collected by default is available in [What Analytics collects](https://support.google.com/analytics/answer/11593727) and in [Firebase Privacy and Security](https://firebase.google.com/support/privacy).

### 2.2 Firebase Crashlytics

We use Firebase Crashlytics to receive crash reports and diagnostic information when the App crashes or encounters an error. A crash report is sent to Firebase when the crash occurs or on the next launch of the App.

Crash reports may include:

- Crash and error information, including stack traces, exception type and message, and the state of the app at the time of the crash.
- Device and app information, such as device model, operating system and version, app version, CPU architecture, available memory and disk space, whether the device is rooted, and device state such as screen orientation and whether the App was in the background.
- Identifiers such as the Crashlytics installation UUID, the Firebase installation ID, and a session identifier.
- The time of the crash and information about the app's loaded binary images.

We use crash reports to identify, prioritize, and fix bugs and to improve the App's stability. We do not use them for advertising. Crash reports are not intended to contain the notes you save. As with any diagnostic system, a crash report may occasionally include limited fragments of data that were being processed when the error occurred; we do not use crash reports to read or reconstruct your notes. When both Crashlytics and Analytics are enabled, Firebase also records an app-exception event in Analytics, so crash occurrence data may appear in Analytics reports.

### 2.3 Firebase Cloud Messaging and notifications

We use Firebase Cloud Messaging (FCM) to deliver informational notifications, or announcements, about new apps, app updates, and related news. When the App starts, each installation subscribes to a shared announcements topic. Announcements are sent to all subscribed installations rather than being individually targeted.

To deliver messages, FCM processes the Firebase installation ID and messaging identifiers, app and device information, and message-related and delivery data. We do not maintain our own server or user database for notifications, and we do not receive your notes through FCM. Google processes this information as described in [Firebase Privacy and Security](https://firebase.google.com/support/privacy). FCM may temporarily store an undelivered notification while it attempts delivery, for up to 28 days.

Announcements are written by us and are not selected based on your notes. They may contain links to Google Play pages or to other websites. If you tap a notification, the App opens that destination; the analytics event described in Section 2.1 is recorded when the destination is a Google Play page.

On Android 13 and later, the App asks for notification permission once. You can deny this permission, and you can change it at any time in your device settings; QuickShare's core note-taking features continue to work without notifications. The App subscribes to the announcements topic when it starts regardless of whether notification permission is granted, so FCM messages may still be received by the App when notifications are disabled, but they are not shown to you.

### 2.4 Other Google Play services

The App uses Google Play's in-app update feature to check for and offer updates. Google may process app and device information to provide that service under its own privacy policy. Separately, Google Play may collect its own crash, ANR, and performance diagnostics (for example, through Android vitals) for apps distributed through Google Play. That collection is governed by Google's policies, not by this Privacy Policy.

## 3. How we use information

We use the information described in this Privacy Policy to:

- Provide the App's local note-taking, sharing, export, and import features.
- Understand how the App is used and improve its features and usability.
- Diagnose crashes and errors and fix bugs.
- Deliver informational announcements if you allow notifications.
- Maintain the security and integrity of the App and prevent misuse.
- Respond to your questions, support requests, and privacy rights requests.
- Comply with applicable legal obligations.

We do not use your notes for analytics, crash reporting, or notifications because they are not sent to us. We do not sell or rent personal information, and we do not use it for targeted advertising or to build advertising profiles.

## 4. Legal bases for processing (EEA, UK, and Switzerland)

If you are located in the European Economic Area, the United Kingdom, or Switzerland, we process personal data on the following legal bases:

- **Legitimate interests.** We process analytics, crash-reporting, and security information because we have a legitimate interest in operating, understanding, improving, and securing the App. We have considered your rights and freedoms in doing so.
- **Consent.** Where applicable law or the feature requires consent, we rely on your consent. For example, the Android notification permission allows the App to show you announcements. You can withdraw consent at any time through your device settings or by contacting us.
- **Legal obligations.** We may process information when necessary to comply with applicable law, respond to lawful requests, or protect our legal rights.

You have the right to object to processing based on our legitimate interests. To do so, contact us using the details in Section 13.

## 5. Sharing and disclosure

We share information only as described below:

- **Google.** We share information with Google LLC and its affiliates for Firebase Analytics, Firebase Crashlytics, Firebase Cloud Messaging, and Google Play services, as described in Section 2. Google processes this information as our service provider/processor and under its own terms and privacy policy.
- **With your direction.** If you share a note with another app, export it to a file, or open a link from a notification, you direct that transfer. The recipient's privacy practices apply.
- **Legal and safety reasons.** We may disclose information if required to do so by law, or if we believe in good faith that disclosure is necessary to comply with a legal process, protect our rights or property, protect your safety or the safety of others, investigate fraud, or respond to a government request.
- **Business changes.** If the App or its development is transferred to another person or entity, we may transfer information as part of that transfer, subject to this Privacy Policy and applicable law.

We do not sell your personal information, rent it, or share it with data brokers, advertisers, or other third parties for their own marketing purposes.

## 6. Data retention

| Information | Retention |
| --- | --- |
| Notes and settings stored on your device | Kept on your device until you delete the data, clear the App's storage, or uninstall the App. Android backups may keep a copy according to your backup settings. |
| Firebase Analytics data | User-level and event-level data is retained for the period configured in our Analytics property, which is no longer than 14 months. Aggregated reports may be retained longer. |
| Firebase Crashlytics data | Firebase Crashlytics retains crash reports and associated identifiers for 90 days before starting the process of removing them from live and backup systems. |
| Firebase Cloud Messaging data | Firebase retains Firebase installation IDs until they are deleted; after deletion, copies are removed from live and backup systems within 180 days. Undelivered messages may be stored for up to 28 days while delivery is attempted. |
| Emails and support requests | Retained for as long as needed to respond to you and to meet legal obligations. |

Google may retain data for longer where required by law or for security purposes, as described in Google's privacy policy. Some information may remain in backups or logs for a limited period after deletion, as permitted by applicable law.

## 7. Security

We take reasonable steps to protect the information the App processes:

- Your notes and settings are stored in the App's private storage and are protected by Android's application sandbox. The security of your device, including your screen lock and device encryption, is important for protecting that data.
- Firebase encrypts data in transit using HTTPS, and Google states that Firebase Crashlytics and Firebase Cloud Messaging data is encrypted at rest. You can read more in [Firebase Privacy and Security](https://firebase.google.com/support/privacy).
- We do not operate a server for your notes, so a server breach cannot expose them. If you lose your device, we cannot recover your notes for you.

No method of transmission or storage is completely secure. Please do not send sensitive information to us by email, and keep your device and Google account secure.

If you find a security vulnerability in the App or have a concern about how it protects your privacy, please email us at [osipovts@yandex.ru](mailto:osipovts@yandex.ru) so that we can address it.

## 8. Your choices and rights

### 8.1 Notifications and advertising settings

- **Notifications.** On Android 13 and later, you can allow or deny notifications in the permission prompt or in your device settings (typically **Settings > Apps > QuickShare > Notifications**). On earlier Android versions, you can turn notifications off in the App's notification settings. Turning notifications off does not affect the App's core features.
- **Advertising ID.** You can reset or delete your advertising ID and opt out of Ads Personalization in Android settings (the path varies by device, commonly **Settings > Privacy > Ads** or **Settings > Google > Ads**). This limits the use of the advertising ID but may not stop all Analytics data collection.

### 8.2 Access, deletion, and other rights

The App does not require an account. You can access, export, and delete your notes directly in the App, and you can delete all local App data by clearing its storage or uninstalling it.

You can contact us at [osipovts@yandex.ru](mailto:osipovts@yandex.ru) to exercise your privacy rights. Depending on where you live, you may have the right to:

- Request access to the personal data we hold about you.
- Request correction of inaccurate personal data.
- Request deletion of your personal data.
- Request restriction of, or object to, certain processing.
- Request a portable copy of personal data you provided to us.
- Withdraw consent where processing is based on consent.
- Lodge a complaint with your local data protection authority (in the EEA or UK, your local supervisory authority or the UK Information Commissioner's Office).

Because the App has no accounts and Analytics/Crashlytics data is tied to app installation identifiers rather than to your name, we may not be able to identify which analytics or crash records relate to you. We will still review your request and respond as required by applicable law. We may ask for information needed to verify your request, but we will not ask for more than is reasonably necessary.

### 8.3 California residents

If you are a California resident, you have the right to know what personal information we collect, use, and disclose; to request deletion of your personal information; to request correction of inaccurate personal information; to opt out of the sale or sharing of personal information; to limit the use of sensitive personal information; and not to be discriminated against for exercising these rights.

We do not sell personal information or share it for cross-context behavioral advertising, and we do not collect sensitive personal information as defined by the California Privacy Rights Act. To exercise your rights, contact us at [osipovts@yandex.ru](mailto:osipovts@yandex.ru). You may designate an authorized agent to make a request on your behalf, subject to verification requirements under California law.

## 9. Children's privacy

QuickShare is not directed to children under 13 years of age, or under the age of digital consent in jurisdictions where that age is higher (which may be up to 16 in some countries). We do not knowingly collect personal information from children. The App has no accounts and stores notes locally, but if you believe a child has used the App and that analytics or crash data has been collected, please contact us and we will investigate and take appropriate steps, including deleting information where required by law.

## 10. International transfers

QuickShare's Firebase services are provided by Google, and Google may process and store data in the United States and other countries where it or its service providers operate. If you use the App outside those countries, your information may be transferred to and processed in a country that may have different data protection laws.

Google states that it complies with the EU-U.S. Data Privacy Framework, the UK Extension to the EU-U.S. Data Privacy Framework, and the Swiss-U.S. Data Privacy Framework, and that it uses appropriate safeguards such as Standard Contractual Clauses for transfers. For more information, see [Google's Privacy Policy](https://policies.google.com/privacy) and [Firebase Privacy and Security](https://firebase.google.com/support/privacy).

## 11. Third-party links and services

The App and its notifications may contain links to Google Play pages and other websites. This Privacy Policy does not apply to those third-party services. We encourage you to review the privacy policies of any third-party service you visit. Google's privacy practices are described in [Google's Privacy Policy](https://policies.google.com/privacy).

## 12. Changes to this Privacy Policy

We may update this Privacy Policy from time to time. When we do, we will change the "Last updated" date at the top of this page. If a change is material, we will take reasonable steps to notify you, such as through the App or the Google Play listing, and we will obtain your consent where required by law. We encourage you to review this Privacy Policy periodically.

## 13. Contact us

QuickShare is developed and controlled by Tikhon Osipov. If you have any questions about this Privacy Policy, want to exercise your privacy rights, or have found a security vulnerability, please contact us at:

**Email:** [osipovts@yandex.ru](mailto:osipovts@yandex.ru)

We will try to respond to your request promptly and in any event within the time required by applicable law.

---

Yours sincerely,  
Tikhon Osipov.
