# Kubo Match: CSU Student Housing and Roommate Finder

A web application for Caraga State University students in Ampayon, Butuan City to browse boarding houses, read and post reviews, and find compatible roommates.
CSC 106 Software Engineering 1, Group 14 (CKFN1).

Live site: https://daisylucenas.github.io/kubomatch/

## Features
- Sign-in with a @carsu.edu.ph Google account, plus guest browsing
- Property directory with OpenStreetMap markers and directions
- Reviews with contact details removed, reporting, and a moderation queue
- 10-question compatibility quiz, connection requests, chat, and groups

## Technologies Used
- HTML, CSS, JavaScript
- Leaflet with OpenStreetMap, Lucide icons
- Google Identity Services (sign-in)
- Firebase Anonymous Authentication and Cloud Firestore (shared data)

## Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/daisylucenas/kubomatch.git
   cd kubomatch
   ```
2. Start a local server:
   ```bash
   python -m http.server 8000
   ```
3. Open http://localhost:8000. An internet connection is required.

For your own deployment, add its address to the Google client ID's "Authorized JavaScript origins",
enable Anonymous sign-in in Firebase Authentication, and replace `firebaseConfig` and
`MODERATOR_EMAILS` in `index.html`.

## Known Limitations
- Shared data is not restricted per user. Use it for prototype testing only.
- Sign-in tokens are not verified on a server.
- No email verification link, password reset, or in-app walking route.

## Members
- Aidjon Dave G. Baclaan, Team Lead / Backend Developer
- Daisy P. Lucenas, Frontend Developer / UI Designer
- Mariel M. Santillana, QA and Documentation Lead
