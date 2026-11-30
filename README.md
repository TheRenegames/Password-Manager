# Password Manager

A personal, local-only password manager for Windows and Android.

**Status:** repository set up. No app code yet, and the tech stack has not been chosen.

## Goals

- Logins with flexible fields: username, email, or both, plus a password.
- A configurable password generator with very strong defaults.
- Quick actions to create an account or email login, and to change a password with the old one kept at hand until saved.
- History of every password and username/email change.
- Encrypted SQLite storage, kept locally.
- A master password per session, with a configurable session length.
- On Android, unlock with the phone's fingerprint, PIN, or other screen lock method.
- Sync between phone and desktop, with the option to unlock the desktop from the phone.
- If a server is ever needed, it runs locally on the PC.

## Repository rules

- Never commit a real vault, an export of one, a signing key, or any password. The `.gitignore` covers the common file types, but check `git status` before committing.
