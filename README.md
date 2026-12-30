# Your 2027 Goal: how to put it online

## Firebase (saves the notes)
1. Go to console.firebase.google.com and create a project (you need a Google account, your visitors don't). The free Spark plan is enough to start.
2. Authentication > Sign-in method: enable **Anonymous** and **Email/Password**.
3. Authentication > Users > Add user: your own email and a strong password. Copy its **User UID**.
4. Project settings > Your apps > Web (</>): register the app and copy the config values into `config.js`.
5. Firestore Database > Create database (production mode). Open **Rules**, paste `firestore.rules`, replace `PASTE_OWNER_UID` (it appears twice) with your UID, then Publish.

## GitHub (shows the website)
6. Create a public repository and upload `index.html` and `config.js` (unzipped).
7. Settings > Pages > Deploy from a branch > main > / (root) > Save.
8. Back in Firebase: Authentication > Settings > Authorized domains > add `YOURNAME.github.io`.

Your link: `https://YOURNAME.github.io/REPOSITORY/`

## Removing notes (only you)
Open your link with `#admin` at the end, then enter your email and password.
Use a separate browser or private window if you also want to stay a normal visitor.

The Firebase config is meant to be visible in a web page. The rules are what protect the notes.
