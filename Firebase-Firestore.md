\
In the Firebase console side menu, under `Build`, go to `Firestore Database` and click `Create Database`.  Change rules to make it public for now so you can see that it works, however for security, you should set up your own preferred set of rules to restrict access to unauthorised parties.

<img width="1197" alt="Screenshot 2024-06-23 at 10 58 13" src="https://github.com/karimalsaka/MyAppTemplate/assets/25093211/a17cc94c-58b6-4779-9bed-2e3c3fe5c151">

Choose the `Start in test mode` option if you want to get your app access to the database right away, or choose `Start in production mode` if you want to add access rules right away.

<img width="802" alt="Screenshot 2024-06-23 at 11 00 38" src="https://github.com/karimalsaka/MyAppTemplate/assets/25093211/f2876027-6418-4095-bd43-72996240fa44">

Database access rules can be changed by going to the `Rules` tab after creating your database

<img width="944" alt="Screenshot 2024-06-23 at 11 04 25" src="https://github.com/karimalsaka/MyAppTemplate/assets/25093211/36be717a-22c8-4f66-bef0-74505f7e20a5">

\
Currently when a user signs up, there is logic in the app that creates a new user in `Cloud Firestore`, and some basic properties such as email, user id and creation date (See `func createNewUser` in `UserManager.swift`.

---
[Previous: Sign in with Apple](Sign-in-with-Apple) | [Next: Apple Tracking Transparency](Apple-Tracking-Transparency)