# Take A Note — Privacy Policy

_Last updated: December 21, 2026_

Take A Note ("the app") turns your recordings into a transcript and notes. It is made by Salar Muhammad Umer. This page says what is collected, where it goes and how to remove it.

## What we collect

- **Your sign-in**: the name and email from Apple or Google, through Firebase Authentication. There are no passwords.
- **Your recordings**: the audio you record, the transcript, the notes and the search entry made from it.
- **Usage counters**: how much you have used, so the free recordings and the monthly hours can be enforced.
- **Your subscription status**, through Apple and RevenueCat.

## What stays on your phone

Your recordings and notes are saved on your phone. Your courses, templates and settings are kept on your phone only. Notes you type yourself with the + button are kept on your phone too. In online mode, when you leave one without a title, its first few lines are sent to Google's Gemini to write a title; nothing of it is stored on our server.

## What is sent online, and why

When you record, the audio is uploaded to your own private folder in Google Cloud Storage. Our server (Google Cloud Run) sends the audio, and the text made from it, to Google's Gemini service to write the transcript, the notes and the answers to your questions. When you ask a question about a recording, that recording's transcript and notes are sent too. When you share a translation, the text is sent to Gemini to be translated. Gemini is used through the paid API; Google does not use API content to train its models.

## What we do not do

We do not sell your data, show ads, track you across other apps or use analytics. Your recordings and notes are not visible to other users.

## How long it is kept

- **With a subscription**, online copies are kept until you delete the recording or your account.
- **If a subscription ends and is not renewed**, the online copies of all your recordings are removed 30 days later. The app warns you before that, and your notes, transcripts and recordings stay saved on your phone. You can export all notes from the home screen.
- **Free trial recordings**: the online copy (audio, transcript, notes and search entry) is removed after 30 days unless you have subscribed by then. The notes already on your phone are not touched, but asking questions about them, exporting a translation and the quiz need the online copy.
- **Deleting a recording** in the app removes its audio, transcript, notes and search entry from our storage.
- **Gemini**: audio sent for processing is deleted from Gemini's file storage as soon as processing is done.
- **Abuse prevention**: to stop the free recordings and monthly hours being reset by deleting and re-creating an account, we keep a scrambled (one-way) fingerprint of your Apple or Google sign-in together with those counts and any running subscription, even after you delete your account. It contains no name, email, audio or text.

## Your choices

Delete a recording at any time. Delete your account in Settings → Account and plan: this removes your sign-in and everything stored online, and also clears the notes and recordings from the phone (export them first if you want to keep them). Signing out keeps your notes on the phone; they are cleared only if a different account signs in on that phone. Deleting your account does not cancel a subscription; cancel it in your iPhone's Settings → your name → Subscriptions.

## Who else handles your data

Apple (sign-in with Apple, payments), Google (sign-in with Google, Firebase, Cloud Storage, Cloud Run, Gemini) and RevenueCat (subscription status). Each handles data under its own policy.

## Permissions

The microphone, to record. Photos or the camera, only if you scan a timetable; the picture is read on your phone.

## Children

The app is not directed at children under 13.

## Changes to this policy

If this policy changes, the updated version will be posted on this page with a new date.

## Contact

Questions about this policy, or a request to delete your data? Email **salarumer02@gmail.com**.
