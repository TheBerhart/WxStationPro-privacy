# Privacy Policy for [Wx Station Pro]

**Effective Date:** [Dec 8, 2026]  
**Last Updated:** [Dec 8, 2026]

Wx Station Pro (“we,” “our,” or “us”) provides weather forecasts and airport information to the general public and aviation users. This Privacy Policy explains what information we collect, how we use it, and your choices.

## Information We Collect

We collect the following categories of information:

- **Location Data**: When you allow location access, we collect your device’s approximate or precise location to show relevant local weather and nearby airports. We request “While Using the App” permission whenever possible.
- **Usage Data**: Information about how you interact with the app (features used, screens viewed, crashes).
- **Device Information**: Device type, operating system version, and unique device identifiers needed for app functionality and diagnostics.
- **Optional Account or Feedback Data**: If you contact us or create an account (if offered), we may collect your name, email address, or the content of your messages.
- **Feedback You Send**: If you use Send Feedback in the app, we receive the feedback type and message you write, an optional email address if you choose to give one, and, if you leave "Include app version and device" turned on, your app version, operating system version and device model.
- **FBO Suggestions**: If you suggest a new or changed FBO in the app, we receive the details you enter (such as business name, phone, address, hours, fuel and notes) and an optional email address if you choose to give one.
- **Subscription Status**: To provide Pro features such as T-ATIS, the app sends our server your App Store subscription transaction information. We store only a one-way hash of the transaction ID to count your monthly calls. We never receive your Apple ID, name or payment details.
- **Network Information for Abuse Prevention**: When you send feedback or an FBO suggestion, our server uses a salted, one-way hash of your IP address to apply rate limits. We do not store your IP address itself for these features.

We do **not** sell your personal information.

## How We Use Your Information

We use the information we collect to:

- Provide accurate weather forecasts and airport information based on your location or searched locations.
- Improve app performance, reliability, and features.
- Diagnose and fix crashes or technical issues.
- Respond to your support requests or feedback.
- Comply with legal obligations.

## Phone ATIS (T-ATIS)

T-ATIS lets Pro users request an airport's ATIS or AWOS broadcast as text. When you tap Request ATIS call, our server places an automated phone call to the airport's public FAA ATIS or AWOS phone line using Twilio. The call is made by our server, not from your phone, and it does not use your phone number, contacts or microphone.

Our server records the public broadcast, transcribes it using Cloudflare Workers AI, and turns it into the text you see in the app. Transcripts are machine-generated, may contain errors, and are not for official use. Always confirm on frequency.

The recordings and transcripts contain only the public airport broadcast. They are not linked to you or your device. We keep call recordings for up to 90 days and call history (time, airport, call result and transcript) for up to 180 days to improve transcription accuracy, then they are deleted automatically. A recent transcript may be shown to other users for up to 15 minutes so the same broadcast isn't called again.

## Feedback and FBO Suggestions

When you send feedback or an FBO suggestion, our server files it as an issue in our private GitHub repository so we can review and act on it. Your message, the details you entered and, if included, your app version and device information are stored there.

If you give an email address, it is never added to the GitHub issue. It is stored separately on our server only so we can follow up with you, and it is deleted automatically after 180 days. Giving an email address is optional.

You can ask us to delete your feedback, suggestion or email address at any time by contacting us at the email below.

## Third-Party Services

We may use third-party services to help operate the app, such as:

- Weather and aviation data providers (such as the National Weather Service and the FAA)
- Apple, for App Store subscriptions and purchases
- Cloudflare, for our server, data storage and speech-to-text transcription (Workers AI)
- Twilio, to place automated calls to public airport ATIS and AWOS phone lines
- GitHub, to store feedback and FBO suggestions as issues in our private repository
- Analytics or crash-reporting tools (if used)

These providers only receive the data necessary to perform their services and are required to protect it in accordance with this policy and applicable law.

## Data Retention

We retain information only as long as needed to provide the service, improve the app, or comply with legal requirements. Location data used for current weather/airport display is generally processed in real time and not stored long-term in identifiable form.

Specific retention periods:

- Optional email addresses sent with feedback or FBO suggestions: 180 days.
- Feedback and FBO suggestion content: kept in our private GitHub repository until the issue is no longer needed, or sooner if you ask us to delete it.
- T-ATIS call recordings: up to 90 days. T-ATIS call history and transcripts: up to 180 days. These contain only the public airport broadcast and are not linked to you.
- Hashed subscription transaction IDs used to count T-ATIS calls: about 40 days.
- Hashed IP addresses used for rate limits: up to about 1 day. Duplicate-check fingerprints of submissions: 30 days.

## Your Choices and Rights

- You can control location access at any time in your device Settings.
- You may request access to, correction of, or deletion of your personal data by contacting us at the email below.
- You can stop using the app at any time.

If you are in a region with additional privacy rights (such as the European Economic Area, California, or similar), you may have further rights regarding your data. Contact us to exercise them.

## Children’s Privacy

Wx Station Pro is not directed at children under 13 (or the applicable age in your region). We do not knowingly collect personal information from children.

## Changes to This Policy

We may update this Privacy Policy from time to time. We will post the revised version here and update the “Last Updated” date. Continued use of the app after changes constitutes acceptance of the updated policy.

## Contact Us

If you have questions about this Privacy Policy or our data practices, please contact us at:

**Email:** [erhartaviation@gmail.com]  
**Developer / Company:** Erhart Aviation Services LLC

Thank you for using Wx Station Pro.
