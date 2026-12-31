# Security migration — MASC-Attendance

Status: **prepared, not yet cut over.** The live app still uses the old
username/password login. This document is the exact order to finish the
move to Firebase Auth without locking Admin/Staff/HOD out.

Firebase project: `college-attendance-syste-62e89`

## What is already done in this repo (safe, no lockout)

- Default-credential hint and prefilled login values removed from the page.
- The app no longer stores the password in `localStorage`, and old stored
  copies are purged on next open.
- `firestore.rules` and `storage.rules` committed here. **They do nothing
  until published in the Firebase console. Do not publish them yet.**
- Auth-ready code (`app.js`, `index.html`, `firebase.js`, service worker)
  is prepared and syntax-checked, ready to push at cutover: login via
  Firebase Auth email + password, role read from `users/{uid}` (no
  password field), new logins created through Firebase Auth, and
  `saveUser` never writes a password to Firestore.

## Cutover steps for Sreejith (in this order)

0. In the Firebase console, open Firestore Database -> Rules and copy the
   current rules somewhere safe (rollback copy). Do the same for
   Storage -> Rules.
1. Firebase console -> project `college-attendance-syste-62e89` -> Authentication ->
   Sign-in method -> enable **Email/Password**.
2. Authentication -> Users -> Add user: your admin email + a **new strong
   password** (do not reuse the old app password — it was public in the
   source). Copy the new user's **UID**.
3. Firestore Database -> Data -> `users` collection -> Add document with
   document ID = that UID, fields:
   - `role` (string) = `admin`
   - `email` (string) = the admin email from step 2
   - `department` (string) = `` (empty) or your department
   - `year` (string) = `` (empty)
   - `createdAt` (string) = today's date/time, e.g. `2027-01-01T00:00:00.000Z`
   - **No `password` field.**
4. Repeat steps 2-3 for every Staff/HOD/CR who must log in on day one,
   with their own email and a new password you give them privately.
   Role values:
   - `admin`: role = `admin`
   - `hod`: role = `hod`
   - `staff`: role = `staff`
   - `cr`: role = `cr`
   (After cutover, new logins can also be created inside the app from
   Manage Users — it creates the Auth user + role document for you.)
5. Tell Muse: "attendance auth cutover pannu" — Muse pushes the prepared
   Auth-ready code. Nobody should use the app during the few minutes of
   steps 5-7.
6. Immediately after the push: Firebase console -> Firestore Database ->
   Rules -> paste the contents of `firestore.rules` from this repo ->
   Publish. Then Storage -> Rules -> paste `storage.rules` -> Publish.
7. Test on your phone: admin login (email + new password), one staff
   login, students list loads, save one attendance record, logout.
8. Cleanup after tests pass:
   - Firestore `users` collection: delete every old document that has a
     `password` field (the old plaintext logins). Keep only `users/{uid}`
     role documents.
   - Rotate the old admin credential anywhere else it was reused.
   - Old usernames no longer work; everyone logs in with email now.

Note: `Madha-Attendance-MASC` uses this same Firebase project, so steps 1-4
and the rules publish cover both apps. Cut both over in the same window.
Timetable entries saved under an old username will not load after cutover
(they are matched by login email now): update each entry's
`staffUsername` field in Firestore to the staff email, or re-add the
timetable after cutover.

## Rollback

- Before step 6: reverting the cutover commit restores the old login.
- After step 6: also restore the old rules copied in step 0.
