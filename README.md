<div align="center">

# Daybook

**A private, offline diary, to-do list and event planner for your phone.**

Write daily entries with photos, rate your day, track tasks and events, and lock it all behind your own PIN. Everything stays on your device.

![Version](https://img.shields.io/badge/version-1.0.0-2563eb)
![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Web-7c3aed)
![Offline](https://img.shields.io/badge/works-offline-059669)
![License](https://img.shields.io/badge/license-MIT-orange)

</div>

---

## Screenshots

> Add your own screenshots to `docs/screenshots/` using the file names below and they will appear here automatically.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/01-login.png" width="200" alt="Login"><br><sub>Login</sub></td>
    <td align="center"><img src="docs/screenshots/02-home-calendar.png" width="200" alt="Home calendar"><br><sub>Home calendar</sub></td>
    <td align="center"><img src="docs/screenshots/03-diary-entry.png" width="200" alt="Diary entry"><br><sub>Diary entry</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/04-todo.png" width="200" alt="To-do list"><br><sub>To-do list</sub></td>
    <td align="center"><img src="docs/screenshots/05-events.png" width="200" alt="Events"><br><sub>Events</sub></td>
    <td align="center"><img src="docs/screenshots/06-settings.png" width="200" alt="Settings"><br><sub>Settings</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/07-light-mode.png" width="200" alt="Light mode"><br><sub>Light mode</sub></td>
    <td align="center"><img src="docs/screenshots/08-pin-lock.png" width="200" alt="PIN lock"><br><sub>PIN lock</sub></td>
    <td align="center"><img src="docs/screenshots/09-birthday.png" width="200" alt="Birthday theme"><br><sub>Birthday theme</sub></td>
  </tr>
</table>

---

## Features

**Diary**
- Monthly calendar home page. Days with entries, events and ratings are marked.
- Entries with an optional headline, text and up to 4 photos.
- Handwriting-style notebook font with ruled lines.
- Star rating (1 to 5) for every day, with a matching encouraging message.
- Edit or delete entries any time. Search-free, calendar-first browsing.

**To-do list**
- Add, complete, and delete tasks.
- Optional reminder time for each task.
- Clear all completed tasks in one tap.

**Events**
- Title, date, optional time and note.
- Upcoming and past events listed separately.
- Events also appear on the calendar day.

**Privacy and security**
- Multiple accounts on one device, each with fully separate data.
- Sign up with name, profile photo, date of birth, mobile number and password.
- Log in with mobile number and password.
- Optional app PIN (4 to 6 digits) to open the app, like an app lock.
- Change password and PIN from Settings.
- Passwords and PINs are stored as salted PBKDF2 hashes, never as plain text.

**Personalisation**
- Light and dark mode switch.
- Background color or your own background image.
- Card color and header card color.
- Text color adjusts automatically so everything stays readable.
- Birthday theme with a greeting on the user's date of birth.

**Notifications**
- Choose a tone for event reminders and for to-do reminders (Silent, Chime, Bell, Pulse, Soft, Ripple).
- Optional system notifications.

**Navigation**
- Swipe left or right to move between Diary, To-do and Events.
- Profile menu at the top right with quick access to everything.

---

## How to use

### 1. Create your account
1. Open the app and tap **Sign up**.
2. Add a profile photo (optional), your full name, mobile number, date of birth and a password.
3. Tap **Create account**. You will be offered a quick PIN for next time.

### 2. Log in
- Enter your mobile number and password, or use your PIN if you set one.
- Forgot your PIN? Choose **Use mobile & password instead**.

### 3. Write a diary entry
1. On the **Diary** tab, tap a day on the calendar.
2. Tap the **+** button.
3. Add a headline, write your entry and attach up to 4 photos.
4. Tap **Save**.

### 4. Rate your day
Under the calendar, tap the stars to rate the selected day from 1 to 5. A message appears that matches your rating. Tap the same star again to clear it.

### 5. Manage tasks and events
- **To-do:** type a task, optionally set a reminder time, and tap **Add**. Tap the circle to complete it.
- **Events:** tap **+**, enter the title, date, time and note, then **Save**.

### 6. Swipe between pages
Swipe left or right anywhere on the page to switch between **Diary**, **To-do** and **Events**, or use the bottom bar.

### 7. Settings
Open the profile menu (top right) and tap **Settings**.

| Section | What you can do |
| --- | --- |
| Account | View all your details and edit your profile |
| Privacy | Set or change your PIN, change your password |
| Appearance | Dark mode, background color or image, card color, header card color |
| Notifications | Pick reminder tones for events and to-dos, allow system notifications |
| About app | Creator, version and storage details |

### 8. App lock
Set a PIN in **Settings > Privacy**. Use **Lock app** in the profile menu to lock instantly, or **Log out** to return to the password login.

---

## Live Demo
<p align="center">
  <a href="https://<Rahul-Dahale>.github.io/<Daybook-App>/">
    <img src="https://img.shields.io/badge/Live_Demo-007ec6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Click Here">
  </a>
</p>

## Download Apk
<p align="center">
  <a href="https://github.com/Rahul-Dahale/Daybook-App/releases/download/v1.0.0/app-debug.apk">
    <img src="https://img.shields.io/badge/Download_App-2ea44f?style=for-the-badge&logo=android&logoColor=white" alt="Click Here">
  </a>
</p>


## Tech stack

- Plain HTML, CSS and JavaScript in a single file
- IndexedDB for offline storage of entries, photos and settings
- Web Crypto (PBKDF2) for password and PIN hashing
- Web Audio API for reminder tones
- Fonts: Kalam and Playfair Display (Google Fonts, open license)

## Privacy

- All data is stored on the device, inside the app. There is no server, no account sync and no tracking.
- Uninstalling the app, or clearing site data in the browser, deletes your diary. Keep this in mind before clearing data.
- The PIN and password stop casual access. They do not encrypt stored data, so they are not a replacement for device encryption and a screen lock.

## Known limitations

- Reminders play and appear only while the app is open. Alerts while the app is closed need Android's native notification feature, which is not included yet.
- Data does not sync between devices and there is no export or backup yet.
- The handwriting and heading fonts load from Google Fonts when online. Offline, the app falls back to similar built-in fonts.

## Roadmap

- [ ] Export and import backup file
- [ ] Native Android notifications for reminders
- [ ] Mood and rating statistics
- [ ] Search across diary entries
- [ ] Tags and favourite entries

## Author

Created by **Rahul Dahale**.

## License

Released under the [MIT License](LICENSE).
