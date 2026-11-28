# Privacy

Ferrite works offline. Nothing leaves your device until you turn on sync.

## With sync on

Your notes, pictures, file names, folder names and tags are encrypted on your
device before they are sent. Only you, and the people you share with, hold the
keys. The server stores the encrypted files and can't read them. Earlier
versions kept for History are encrypted the same way.

The server does see:

- your account's email address, and your display name if you set one;
- how many files you have, how big they are and when they change;
- who is a member of each shared vault, and whether they can edit or only read;
- the names of your devices (such as "Chrome on Linux") and of your vaults
  and shares. This is true of 0.1.6; hiding vault and share names from the
  server is being worked on.

## Your recovery phrase

When you create an account you get a recovery phrase. It is the only way back
into your notes if you lose your devices and forget your password. Nobody
else, including whoever runs the server, can recover them for you.

## The web app

In a browser, the app itself is delivered by the server you open it from, so
you are trusting that server to send you the genuine app. The desktop and
Android apps don't depend on the server in that way.
