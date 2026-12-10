# Tika Lodge — setup guide

Our family Christmas app for Tika Lodge (Frisco, CO · Dec 19–26).
It runs free on **GitHub Pages**. The shared parts (photos, votes, predictions,
chat, scores, white elephant order) are saved in a free **Firebase** database.

Total time: about 20 minutes. No credit card needed.

---

## Step 1 — Create the Firebase project

Easiest on a computer.

1. Go to **https://console.firebase.google.com** and sign in with any Google (Gmail) account.
2. Click **Create a new Firebase project** (also called **Get started** or **Add project**).
3. Project name: type `Tika Lodge`. Click **Continue**.
4. If it asks you to accept the Firebase terms, check the box and click **Continue**.
5. If it offers **Gemini in Firebase**, turn it off and click **Continue**.
6. On **Google Analytics**, flip the switch **off**.
7. Click **Create project**. Wait about 30 seconds, then click **Continue**.

## Step 2 — Create the database

1. In the left sidebar, click **Databases & Storage**, then **Firestore**.
   (On some screens it's under **Build** → **Firestore Database**. If the sidebar is hidden, click the ☰ icon at the top left.)
2. Click **Create database**.
3. If it asks for an edition, choose **Standard edition**. Click **Next**.
4. Leave **Database ID** as `(default)`. For **Location**, pick `nam5 (United States)`. Click **Next**.
5. Choose **Start in production mode**. Click **Create**. Wait for the empty database screen.
6. Click the **Rules** tab at the top of the Firestore page.
7. Click in the big box, select everything (Ctrl+A or Cmd+A) and delete it.
8. Open `firestore.rules` from this folder, copy all of it, and paste it into the box.
9. Click **Publish**. The location can't be changed later, but the rules can.

## Step 3 — Register the app and copy its settings

1. At the top of the left sidebar, click **Project Overview** (the house icon).
2. In the middle of the page, under "Get started by adding Firebase to your app", click the round **`</>`** (Web) icon.
   If you don't see it, click **+ Add app** first, then **`</>`**.
3. **App nickname:** type `Tika Lodge`.
   Leave **"Also set up Firebase Hosting"** unchecked.
   Click **Register app**.
4. The next screen shows a code box. Find this part:

   ```
   const firebaseConfig = {
     apiKey: "AIza...",
     authDomain: "tika-lodge-xxxx.firebaseapp.com",
     projectId: "tika-lodge-xxxx",
     storageBucket: "tika-lodge-xxxx.firebasestorage.app",
     messagingSenderId: "1234567890",
     appId: "1:1234567890:web:abc123..."
   };
   ```
5. Open `config.js` from this folder in a text editor (TextEdit on Mac, Notepad on Windows).
   Copy each value from Firebase over the matching `PASTE...` value. Keep the quote marks and commas. Save the file.
6. Back in Firebase, click **Continue to console**. Firebase is done.

Lost that screen? Click the **gear icon** next to Project Overview → **Project settings** → stay on the **General** tab → scroll to **Your apps** → under **SDK setup and configuration**, choose **Config**. The same values are there.

## Step 4 — Put the app on GitHub Pages

1. Go to **https://github.com** and sign in (or sign up, free).
2. Click **+** (top right) → **New repository**.
   - Repository name: `tika-lodge`
   - Choose **Public** (needed for free GitHub Pages).
   - Click **Create repository**.
3. On the new page, click the link **"uploading an existing file"**.
4. Drag in **all the files inside this folder** (not the folder itself):
   `index.html`, `config.js`, `manifest.webmanifest`, `firestore.rules`, `README.md`,
   `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon-32.png`.
   Click **Commit changes**.
   - Forgot to fill in `config.js`? Click it on GitHub, tap the **pencil** icon, paste the values, and click **Commit changes**.
5. Click **Settings** (top of the repository) → **Pages** (left menu).
   Under *Build and deployment*: Source **Deploy from a branch**, Branch **main**, folder **/ (root)** → **Save**.
6. Wait 1–2 minutes, then refresh. GitHub shows your site address:
   `https://YOUR-GITHUB-USERNAME.github.io/tika-lodge/`

## Step 5 — Share it with the family

Send everyone this link (put your GitHub username in it):

```
https://YOUR-GITHUB-USERNAME.github.io/tika-lodge/#k=sleigh-evergreen-evergreen-pabbeuny
```

The part after `#k=` is the **trip code**. It works like a password: only people with
the full link can see or add photos and votes. If the app ever asks for a trip code,
paste in: `sleigh-evergreen-evergreen-pabbeuny`

Don't post the link publicly. The code on GitHub is public, but your photos and data
are only reachable with the trip code.

### Put it on your home screen (looks like a real app)

- **iPhone:** open the link in **Safari** → tap **Share** → **Add to Home Screen** → **Add**.
  You'll get the golden retriever icon named **Tika Lodge**.
- **Android:** open the link in **Chrome** → tap **⋮** → **Add to Home screen** (or **Install app**).

Open the link from the message first, then add it to the home screen, so the trip code comes along.

---

## Good to know

- **Saving photos to your camera roll:** in Photos, tap **Save all to camera roll**.
  When it says "Ready!", tap it again and choose **Save Images**. Photos save in
  batches of 20. One photo at a time: open it and tap **Save photo**.
  **Download zip** saves everything as a .zip, sorted into a folder per person.
- **Photo size:** photos are stored at up to about 2,000 pixels on the long side
  (plenty for phones and prints up to about 5×7).
- **Free limits:** Firebase's free tier covers 1 GB of storage and 50,000 reads a day,
  which is far more than a family week needs.
- **Changing things later:** edit a file on GitHub (pencil icon) → **Commit changes**.
  The site updates in a minute or two.
