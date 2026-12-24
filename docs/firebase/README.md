# Bring your own Firebase to Lorekeep

Lorekeep sends each player's updates to their phone through a small free Firebase database in your own Google account. Lorekeep has no database of its own for you to use: this guide sets yours up, once, in about 15 minutes. Until then everything else in Lorekeep works; updates go to players as files or chat messages.

You need: a Google account, and the Lorekeep desktop app. Players need nothing: they only open the link you send them.

## 1. Create the project
1. Open [console.firebase.google.com](https://console.firebase.google.com/) and sign in with your Google account.

1. Click **Create a new Firebase project** (the button may say **Create a project** or **Add project**). Give it any name, for example `my-dnd-table`, accept the terms and click **Continue**.

1. Gemini and Google Analytics aren't needed: turn them off and click **Create project**. When it's ready, click **Continue**.

![Name the project. Firebase adds the ID underneath.](img/01-name.jpg)

![Google Analytics off, then Create project.](img/03-analytics.jpg)

## 2. Add the Realtime Database
1. In the left menu open **Databases & Storage › Realtime Database** (or search for it) and click **Create Database**.

1. Pick a location near you (for example **Belgium (europe-west1)**) and click **Next**.

1. Choose **Start in locked mode** and click **Enable**. Lorekeep's rules (next step) open just what it needs.

1. The Data tab shows your database address, ending in `firebasedatabase.app` or `firebaseio.com`. You'll need it in step 7.

![Databases & Storage › Realtime Database.](img/04-rtdb-menu.jpg)

![Pick a location.](img/06-rtdb-location.jpg)

![Start in locked mode, then Enable.](img/07-rtdb-locked.jpg)

![The database address, at the top of the Data tab.](img/08-rtdb-url.jpg)

## 3. Paste the rules
1. Open the **Rules** tab of the Realtime Database.

1. Select everything in the editor and delete it. Copy the rules below and paste them in.

1. Click **Publish**.

These rules let only you write to your players' mailboxes, let each phone read only its own mailbox, and let a phone send you its own updates.

```json
{
  "rules": {
    ".read": false,
    ".write": false,
    "box": {
      "$box": {
        ".validate": "$box.matches(/^[A-Za-z0-9]{32,64}$/)",
        "dm": {
          ".write": "auth != null && (!data.exists() || data.val() === auth.uid)",
          ".validate": "newData.val() === auth.uid"
        },
        "meta": {
          ".read": "auth != null && root.child('box').child($box).child('dm').val() === auth.uid",
          ".write": "auth != null && root.child('box').child($box).child('dm').val() === auth.uid"
        },
        "out": {
          ".read": true,
          ".write": "auth != null && root.child('box').child($box).child('dm').val() === auth.uid",
          "$key": {
            ".validate": "$key.matches(/^[0-9]{13}[A-Za-z0-9]{6}$/) && newData.hasChildren(['v', 'k', 't', 'd']) && newData.child('d').isString() && newData.child('d').val().length <= 900000"
          }
        },
        "in": {
          ".read": "auth != null && root.child('box').child($box).child('dm').val() === auth.uid",
          "$key": {
            ".write": "(!data.exists() && newData.exists() && root.child('box').child($box).child('dm').exists()) || (data.exists() && !newData.exists() && auth != null && root.child('box').child($box).child('dm').val() === auth.uid)",
            ".validate": "$key.matches(/^[0-9]{13}[A-Za-z0-9]{6}$/) && newData.hasChildren(['v', 'k', 't', 'd']) && newData.child('d').isString() && newData.child('d').val().length <= 200000"
          }
        }
      }
    }
  }
}
```

![The rules pasted in. Click Publish.](img/09-rules-pasted.jpg)

## 4. Turn on Google sign-in
1. In the left menu open **Security › Authentication** (or search for it) and click **Get started**.

1. Under **Sign-in method**, pick **Google**.

1. Switch on **Enable**, choose your email as the support email, and click **Save**.

![Sign-in method › Google.](img/11-auth-providers.jpg)

![Enable, pick the support email, Save.](img/12-auth-google.jpg)

## 5. Register a web app and copy its config
1. Go back to the project's home page (**Project Overview** at top left). Under the project name click **+ Add app**, then the **</>** (Web) button.

1. Give it a nickname, for example `Lorekeep`. Leave Firebase Hosting off. Click **Register app**.

1. Firebase shows a block of code with `const firebaseConfig = { … }`. Copy that block from `{` to `}` and keep it for step 7. Then click **Continue to console**.

![The Web (</>) button on the project home page.](img/14-add-web.jpg)

![The config to copy. Yours has your own values.](img/16-web-config.jpg)

> Lost it? It's always at **Project settings** (the gear) › **General** › **Your apps** › **SDK setup and configuration** › **Config**. Make sure it has a `databaseURL` line; if the app was registered before the database, it won't, and you paste the database address by hand in step 7.

## 6. Create a Desktop sign-in client
Lorekeep's desktop app signs you in through your browser. Google needs a client of type **Desktop app** for that, in the same project.

1. Open [console.cloud.google.com/auth/clients](https://console.cloud.google.com/auth/clients). At the top, make sure your Firebase project is the one selected.

1. Click **Create client**. Under **Application type** pick **Desktop app**, name it (for example `Lorekeep Desktop`) and click **Create**.

1. Google shows the **Client ID** and the **Client secret**. Copy both now: the secret is shown only this once. (If you lose it, open the client and add a new secret.)

![Application type: Desktop app.](img/19-client-type.jpg)

![Copy the client ID and the client secret.](img/21-client-created.jpg)

> If Google asks you to set up the **Google Auth Platform** first, enter an app name (for example `Lorekeep`) and your email, pick **External**, and finish. Then check **Audience**: if it says **Testing**, add your own Google account under **Test users** (or click **Publish app**).

## 7. Paste everything into Lorekeep
1. In the Lorekeep desktop app open **Settings › Data and app › This computer** (before version 147: **Settings › This computer**). Find the **Players' phones** card and click **Set up your Firebase project…**. The **Players** page has a button that opens the same card.

1. Paste the config from step 5 into **Firebase config**. Lorekeep fills in **Database URL** from it; if it stays empty, paste the address from step 2.

1. Paste the **Client ID** and the **Client secret** from step 6, and click **Save**.

1. Click **Sign in with Google to send to phones**. Your browser opens; pick your account and allow it. Back in Lorekeep the card says you're signed in on your own project.

1. Open **Party › Players** and press **Copy phone link** beside each player (before version 147: in the Players' updates dialog). Send each player only their own link. On an iPhone, the player first adds Lorekeep to the Home Screen, then taps **Open what your DM sent** in it and pastes the link. If you used Lorekeep's phone updates before version 145, make new links: the old ones no longer work.

![Settings › This computer › Players' phones, with the form open. Values are made up.](img/23-lk-form.png)

![After Save and sign-in: using your own project.](img/25-lk-own.png)

## If something goes wrong

| Lorekeep says | What to do |
|---|---|
| Google sign-in is off in your Firebase project | Step 4: Authentication › Sign-in method › Google › Enable, then Save. |
| Google refused the client ID or secret | Step 6: the client must be a **Desktop app** in the **same** project as the database. Paste both again; if the secret is lost, add a new secret to the client. |
| Not signed in, and Google said the app is being tested | Google Auth Platform › Audience: add your Google account under Test users, or set the app to In production. |
| Your Firebase project refused to write (before version 147: Sending to phones isn't set up yet) | Step 3: paste the rules into Realtime Database › Rules and click **Publish**. A new database refuses everything until then. |
| That isn't a Realtime Database URL | The config had no `databaseURL`. Copy the address from Realtime Database › Data into Database URL. |
| A player's phone gets nothing, or says the link no longer works | The link was made before you set up your own project. Make a new link for that player and send it again. |

Moving to another Firebase project later? **Settings › Data and app › This computer › Players' phones › Change…**, then sign in again and send new links.

_The pictures come from a throwaway project made for this guide and deleted afterwards. Every name, email, ID and key in them is made up. The rules above are `tools/sync/rules.json` in Lorekeep's code._
