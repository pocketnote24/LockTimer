# LockTimer Privacy Policy

**Effective date:** August 18, 2026  
**Last updated:** August 18, 2026

## Overview

LockTimer is a focus timer that stores its timer, settings, and productivity records locally on your device. LockTimer does not require an account, does not provide cloud synchronization, and does not operate a backend server that receives your timer or productivity data.

LockTimer displays banner advertisements supplied by Google AdMob. Google and its advertising services may process certain device, network, consent, and advertising information as described below. This advertising processing is separate from the information LockTimer stores locally.

## Information Stored by LockTimer

Depending on how you use the app, LockTimer stores the following information locally:

- Focus task names you enter.
- Completed focus-session History, including task name, planned duration, start time when available, completion time, and an internal session identifier.
- Current timer and recovery state, including session type, timer status, planned and remaining duration, expected end time, task name, and cycle progress.
- Settings such as focus and break durations, long-break interval, appearance preference, sound and vibration choices, and auto-start preferences.

This information is used to run and recover the timer, display History, apply your settings, and calculate productivity summaries.

## Local Storage and Productivity History

LockTimer stores application records in an SQLite database in the app's private storage on your device. LockTimer does not upload task names, completed-session History, settings, or timer recovery state to a LockTimer-operated server.

Statistics such as today's completed sessions, today's focused duration, and this week's focused duration are calculated on your device from locally stored completed-session History. These statistics are not uploaded by LockTimer.

LockTimer does not currently offer cloud backup or synchronization. Device or operating-system backup behavior, if enabled by you, is controlled by your device platform and account settings rather than by a LockTimer server.

## Advertising

LockTimer uses the Google Mobile Ads SDK to display banner advertisements. When advertising is available, Google may process information needed to provide, measure, secure, and, where permitted, personalize or limit personalization of ads. Depending on your device, choices, region, and applicable requirements, this information may include:

- Device and app information.
- Internet Protocol (IP) address and network information.
- Advertising identifiers or similar device identifiers where available.
- Consent and privacy-choice signals.
- Ad impressions, interactions, and related usage information.
- Diagnostic, security, and fraud-prevention information.

LockTimer does not send your focus task names, local History, timer state, or app settings to Google AdMob through its application code.

LockTimer does not request device location permission. Google may use network information, such as an IP address, to infer general location as described in Google's own policies.

## Consent and Privacy Choices

LockTimer uses Google's User Messaging Platform (UMP) consent system. A consent message or privacy-choice control may be shown depending on your region, Google's determination, and applicable requirements. Not every user will necessarily see the same consent message.

LockTimer checks whether ads may be requested before initializing and displaying them. When Google indicates that additional privacy choices are required, LockTimer provides a **Privacy choices** control in Settings so you can revisit those choices.

Your advertising choices are handled through Google's consent system. The availability and effect of particular choices may vary by region and applicable requirements.

## Notifications

LockTimer uses local notifications to alert you when a focus session, short break, or long break finishes. These notifications are scheduled on your device; LockTimer does not use a LockTimer-operated remote push-notification server.

Notification permission is optional and is requested when needed for timer completion alerts. If permission is denied, the timer continues to work, but completion notifications may not appear. Scheduled notification data contains timer-related identifiers, session type, and expected completion time. It does not contain your focus task name.

## Sound and Vibration

LockTimer can play a bundled completion sound and trigger device vibration when a timer finishes. These features are controlled by your local Settings. Sound and vibration are device feedback actions and are not treated by LockTimer as collected personal information.

LockTimer does not record audio and does not request microphone access.

## Permissions

LockTimer may use the following Android capabilities for its features:

- **Notifications:** to show optional local timer-completion alerts.
- **Exact alarm scheduling:** to schedule timer-completion alerts at the intended time where supported by Android.
- **Vibration:** to provide optional timer-completion feedback.
- **Audio settings:** to play and manage the local completion sound.
- **Internet/network access:** for Google AdMob advertisements and Google's consent and privacy-choice services.

LockTimer does not provide features that access your precise device location, contacts, SMS messages, camera, microphone, or personal files and media. It does not collect payment information.

## How Information Is Used

LockTimer uses locally stored information only to provide app functionality, including:

- Running, pausing, resetting, and recovering timer sessions.
- Remembering your task and timer configuration.
- Creating and displaying completed-session History.
- Calculating local productivity statistics.
- Applying appearance, duration, feedback, and auto-start settings.
- Scheduling local timer-completion notifications.

LockTimer does not use its own analytics or crash-reporting service. Development builds may write limited advertising readiness and error diagnostics to the local development console; these diagnostics do not include task names or History records and are disabled in production builds.

## Data Sharing

LockTimer does not transmit your locally stored task names, History, timer state, settings, or productivity summaries to LockTimer-operated servers, because no such server or cloud-sync service exists.

Google may receive and process advertising and consent-related information through the Google Mobile Ads SDK and UMP as described in the Advertising and Consent sections. LockTimer's developer does not sell your locally stored task, timer, History, or settings data.

## Data Retention and Deletion

Your current timer state and settings remain on your device so they can survive app restarts. Settings and the active timer record are updated as you use the app.

Completed focus-session History remains in local app storage. LockTimer does not currently provide a control for deleting individual History records inside the app.

You can generally remove LockTimer's locally stored application data by clearing the app's storage in Android settings or uninstalling the app. Uninstalling may not remove copies maintained independently by a device or operating-system backup service. Information processed by Google is retained and deleted according to Google's policies and your available Google privacy controls.

## Security

LockTimer keeps its application records in app-private local storage provided by the operating system. This limits ordinary access by other apps, but no device, storage system, or transmission method can be guaranteed to be completely secure. Keeping your device software current and using device access controls can help protect locally stored information.

## Children's Privacy

LockTimer is a general productivity tool and is not designed specifically for children. LockTimer does not operate accounts or a server that collects task, timer, or History data from users. Parents and guardians should review the app and Google's advertising privacy information when deciding whether its use is appropriate for a child.

## Third-Party Services

The third-party services used for advertising and related privacy choices are:

- [Google AdMob and Google Mobile Ads](https://support.google.com/admob/answer/6128543)
- [Google User Messaging Platform](https://developers.google.com/admob/android/privacy)
- [Google Privacy Policy](https://policies.google.com/privacy)
- [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites)

These services operate under Google's terms and privacy practices. LockTimer does not control Google's independent processing or retention practices.

## Changes to This Privacy Policy

This policy may be updated when LockTimer's features, data practices, or third-party services change. The **Last updated** date at the top of this page will identify the latest revision. Material changes should be reviewed before a new app release is published.

## Contact Us

For questions or requests concerning this Privacy Policy, contact:

**pocketnote.support@gmail.com**
