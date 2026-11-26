# Login + user database setup (free, about 10 minutes)

GitHub Pages only hosts static files, so it cannot store users itself. This uses
Firebase (free Spark plan) for the database and sign-in. Passwords are handled and
hashed by Firebase. They never appear in your code or on GitHub.

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com and select Add project.
2. Build > Authentication > Get started > enable Email/Password.
3. Build > Firestore Database > Create database (production mode, any region).
4. Firestore > Rules tab: paste the contents of `firestore.rules` and Publish.

## 2. Connect the page
1. Project settings (gear icon) > Your apps > Web (</>) > register an app.
2. Copy the `firebaseConfig` values into `login/index.html`, replacing the placeholders.
3. Authentication > Settings > Authorized domains > add `yourusername.github.io`.

## 3. Upload to GitHub
Put the `login` folder in the root of your repository next to `index.html`, commit, and push.
The page will be at `https://yourusername.github.io/login/`.
Add a link in your portfolio: `<a href="login/">Sign in</a>`.

## 4. See who has logged in
Firebase console > Firestore Database > `users` collection. Each record has name, email,
createdAt, lastLogin and loginCount. Authentication > Users lists all accounts too.
Only you (as project owner) can see everyone. Visitors can only see their own record.
