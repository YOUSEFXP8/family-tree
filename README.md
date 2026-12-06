# شجرة العائلة · Family Tree

A family tree that anyone with the link can view. Only the admin account can add, edit or delete. It's a static site on Vercel, with data in Firebase (project `family-tree-e6b1d`). There is no build step.

```
index.html       the whole app
config.js        Firebase web config + admin email
firebase.js      Firebase SDK 13.4.0, bundled locally
firestore.rules  copy of the published rules: public read, admin-only write
vercel.json      headers (no search-engine indexing)
```

## Editing

Press **دخول / Sign in** in the header and use username `admin` and the admin password. The username maps to `admin@familytree.app`, which is an Email/Password user in Firebase Authentication. To change the password, go to Firebase console → Authentication → Users → the user's menu → Reset password, or delete the user and add it again.

## Rules

`firestore.rules` is the same as what's published under Firestore → Rules. If you change one, change the other.

## Backups

Every few months, press **نسخة احتياطية (JSON)** while signed in and keep the file somewhere safe. To restore, use **استيراد نسخة احتياطية**.
