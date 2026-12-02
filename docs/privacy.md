# Ferrite privacy policy

Ferrite is made by yudjinn. Contact: [ferrite@yudjinn.dev](mailto:ferrite@yudjinn.dev).

Ferrite works offline. Nothing leaves your device until you turn on sync.

## With sync on

Your notes, pictures, file names, folder names, vault names and tags are encrypted on your
device before they are sent. Only you, and the people you share with, hold the
keys. The server stores the encrypted files and can't read them. Earlier
versions kept for History are encrypted the same way.

The server does see:

- your account's email address, and your display name if you set one;
- how many files you have, how big they are and when they change;
- who is a member of each shared vault, and whether they can edit or only read;
- the names of your devices (such as "Chrome on Linux").

Since 0.1.7 the names of your vaults and shared folders are encrypted too:
the server can't read them (it sees only roughly how long they are).

Apps from 0.1.7 on also tell the server which version of Ferrite they are
(a number such as 0.1.7, not which device or system), so the server can say
when an app is too old for it. The server doesn't keep it.

## Update checks

The desktop app looks for new versions once a day and when it starts, on
GitHub, where the downloads are, never on your sync server. GitHub sees your
computer's IP address and the app's version when it checks; nothing about
your account or your notes is sent. Settings → Updates turns the check off.
The Android app doesn't check by itself.

## Embedded players

A YouTube, Vimeo, Spotify or OpenStreetMap link on a line of its own shows
as a player in your note. Nothing is loaded from that service until you tap
**Load player** (or turn on Settings → Load embedded players automatically,
on that device). Once a player loads, that service sees your IP address and
what you play, under its own privacy policy. The app keeps no cookies for
players, uses YouTube's no-cookie player and asks Vimeo not to track you.

## Crash reports and diagnostic logs

If the app closes unexpectedly, it saves a crash report on your device: in
the app's private storage on Android, in Ferrite's data folder on a
computer, in your browser's storage for the web app. It keeps the last five
and shows each one to you once, the next time it starts. **Reports stay on
your device until you choose to send one**: the app never sends them by
itself, and no third-party crash-reporting service is used. If you choose
"Email it", the report goes from your own email app to
[ferrite@yudjinn.dev](mailto:ferrite@yudjinn.dev), and it is used only to
find and fix the problem.

A report contains:

- what went wrong and where in the app's code;
- the app version;
- your device type and operating system version (for the web app, your
  browser's user agent);
- how long the app had been running;
- a list of the last things the app did, such as "opened a note", "sync
  finished: 2 up, 0 down" or "sync failed (code 503)".

On Android it can also include Android's own technical record of the crash
(the signal and the code locations involved). It does **not** contain the
text of your notes, the names of notes, folders or vaults, tags, email
addresses, passwords, recovery phrases or keys: names and quoted text are
replaced by short random codes before anything is saved.

"Copy diagnostic log" in Settings → About copies the same kind of
information when there was no crash, for you to paste into an email if you
like.

If you installed the app from Google Play, Google may also collect crash
information through Android vitals, under Google's own terms.

## Your recovery phrase

When you create an account you get a recovery phrase. It is the only way back
into your notes if you lose your devices and forget your password. Nobody
else, including whoever runs the server, can recover them for you.

## The web app

In a browser, the app itself is delivered by the server you open it from, so
you are trusting that server to send you the genuine app. The desktop and
Android apps don't depend on the server in that way.

## Deleting some of your data

You can delete part of what the server keeps without deleting your account.
Each of these happens in the app, at once:

- **A note, picture or folder:** delete it in the app. The server keeps its
  earlier versions, encrypted, so Recently deleted can bring it back for
  about 90 days. To remove those versions at once, use Free up space (below).
- **Earlier versions of your files:** Settings → Account → Account and sync…
  → Storage and usage → Free up space. It clears version history, including
  that of deleted files, for good; your current files stay.
- **A whole vault:** Settings → Account → Account and sync… → Sharing… →
  Delete vault…. It deletes the vault from the server, with all its files and
  their history; you choose whether your devices keep the notes.
- **A device:** Settings → Account → Account and sync… → Manage devices, then
  sign it out. Its name and id are deleted from your account.

Copies in the server's backups are gone within 14 days.

## Deleting your account

Settings → Account → Account and sync… → Delete account… deletes your
account, every vault you own with its stored files and their history, and
your devices and sign-ins. It happens at once and can't be undone. Notes on
your own devices stay there. A vault you own that other people are in has to
be handed to one of them, or deleted for everyone, first; the Delete account
screen shows how. Copies in the server's backups are gone within 14 days.

The web app explains the same steps without signing in: open it and add
`/delete-account` to its address.

## Contact

Questions about your data, or a deletion request if you can no longer sign
in: [ferrite@yudjinn.dev](mailto:ferrite@yudjinn.dev). Write from the email
address of your account.
