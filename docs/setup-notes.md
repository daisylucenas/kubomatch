# Setup Notes

## Run locally
1. Clone: `git clone https://github.com/daisylucenas/kubomatch.git`
2. In the folder, run `python -m http.server 8000`
3. Open http://localhost:8000

## Services used
- Google Identity Services for CSU account sign-in. The site address must be listed under "Authorized JavaScript origins".
- Firebase Anonymous Authentication (SDK 10.14.1).
- Cloud Firestore: shared data is stored in one document, `kuboMatchShared/v1`.

## Settings in index.html
- `firebaseConfig`: identifies the Firebase project.
- `MODERATOR_EMAILS`: accounts that see the Moderation Queue.
- `MIN_GROUP_SIZE`: members needed for an active group (2).

## Known limitations
- Shared data is not restricted per user.
- Sign-in tokens are not verified on a server.
- Moderator checks run only in the browser.
