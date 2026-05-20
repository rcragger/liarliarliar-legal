# Privacy Policy

_Last updated: 2026-05-19_

This policy explains what data **Liar Liar Liar** (the app) collects, how it's
used, and the choices you have. The app is operated by AutoLeads
(contact: r.cragger@gmail.com).

## What we collect

### Account information
When you sign in we receive, from your chosen identity provider (Apple, Google,
or email/password), an opaque user identifier and — if you grant the scope —
your email address and display name. We store this in our Firebase
Authentication tenant to keep you signed in across sessions.

If you sign in anonymously (guest mode), we generate a random ID with no
personal data attached. You can later upgrade a guest account to an
email-linked account.

### Profile + gameplay data
We store, in our Firestore database:
- Your display name and chosen avatar color.
- The groups you belong to (group name, invite code, member list).
- The matches you've played, including the bluffs you wrote, the votes you
  cast, and your scores.
- A push-notification token (FCM) per device, so we can ping you when it's
  your turn.

### Diagnostic information
Firebase Authentication and Cloud Functions log standard operational
metadata: timestamps, IP address, error codes, and the user ID of the signed-in
caller. We don't use this for advertising or sell it.

## How we use it

- To run the game: route your bluffs and votes to the right match, score
  rounds, and send push notifications.
- To detect abuse and debug crashes.
- To send the bluffs you submit to **OpenRouter** (a third-party LLM gateway)
  so an AI judge can group similar answers together and so AI opponents can
  write their own bluffs. Only the prompt text and the player-submitted bluff
  text are sent — no account identifiers, names, or emails. See
  [OpenRouter's privacy policy](https://openrouter.ai/privacy).

We don't sell personal data, run ad networks, or share it with third parties
beyond what's listed above.

## Where it lives

Data is stored in Google's Firebase infrastructure (us-east1 region).
Sub-processors:
- **Google / Firebase** — authentication, database, push notifications,
  serverless functions.
- **Apple** — Sign in with Apple, APNs push delivery (iOS only).
- **OpenRouter** — anonymous LLM calls during gameplay.

## Your choices

- **See your data**: every piece of data tied to your account is visible to
  you in-app (profile sheet, your groups, your matches).
- **Delete your account**: open the profile sheet → "Delete account". This
  removes you from every group, wipes your push tokens, anonymizes your
  display name in past matches, and deletes your sign-in credentials. The
  action is immediate and cannot be undone.
- **Withdraw push consent**: turn off notifications in your OS settings.

## Children

The app is not directed at children under 13 and we do not knowingly
collect personal data from them. If you believe a child has signed up,
contact us at r.cragger@gmail.com and we will delete the account.

## Changes

We'll update the "last updated" date above when this policy changes
materially. Continued use after a change constitutes acceptance.

## Contact

Questions or requests: **r.cragger@gmail.com**
