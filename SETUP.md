# Hisora Admin Panel — setup

Panel: https://visualfizzagency.github.io/hisora-admin/
Owner-only (newmarketonlinebd@gmail.com / hellomdayub@gmail.com), noindex.
No secrets in code — protection is Firebase login + Firestore rules.

## Honest state today
The app uses Firebase Auth (Google) but does NOT sync user profiles to
Firestore yet, and money data is local-only on each phone. So the panel
list stays empty until steps 1–3 below are done. After that, every login
adds/updates one row automatically.

## One-time setup (Firebase console, project hisora-dd6cd)
1. Firestore Database → Create database (production mode, any region).
2. Authentication → Settings → Authorized domains → add
   `visualfizzagency.github.io` (needed for Google login on the panel).
   Also enable Email/Password provider if owner wants email login.
3. Firestore → Rules → paste `firestore.rules` from this repo → Publish.

## App change needed (next Hisora update)
Add `cloud_firestore` to pubspec, then after any successful login
(Google or email) write the profile doc:

```dart
await FirebaseFirestore.instance.collection('users').doc(user.uid).set({
  'name': user.displayName,
  'email': user.email,
  'photo': user.photoURL,
  'provider': user.providerData.first.providerId, // google.com / password
  'createdAt': FieldValue.serverTimestamp(),       // only set if doc is new
  'lastSeenAt': FieldValue.serverTimestamp(),
  'platform': 'Android',
  'appVersion': '<version>',
}, SetOptions(merge: true));
```

(Use a get() first so createdAt is not overwritten on later logins.)
Privacy policy should mention account profile storage in Firebase.
