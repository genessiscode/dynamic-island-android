# Privacy policy

_Last updated: 1 December 2026_

Genessis;iLand ("the app") is published by genessiscode.

**The app collects no data.** There are no ads, analytics, crash reporters or accounts. The network
is used in two places. **Software Update** downloads a small `update.json` from GitHub when you tap
Check, and the APK when you tap Update. **Live team logos** send only the team name to ESPN's public
sports directory (`site.web.api.espn.com`) and download the returned image from its CDN
(`a1.espncdn.com`); the image is cached on the phone. Nothing about you, your phone, your apps or
the notification text is sent. Neither is a periodic background check; the logo lookup runs only
while a live sports card is shown.

What the app processes, **only on your device**:

- **Notifications and media sessions** (via Notification access): used to display content in the
  island, send quick replies you type, and control playback. They are held in memory while shown.
  If you use the **Notification Inbox**, notifications are also kept in the app's private storage,
  **encrypted** with a key held in the Android Keystore, until you clear them or the retention
  period you choose ends.
- **Foreground app name** (via the Accessibility service, window-state events only): used to hide
  an app's own activity while you're in that app. The service **can't read screen content**
  (`canRetrieveWindowContent=false`).
- **Settings** you choose (theme, size, enabled apps, pinned note) are saved in the app's private
  storage and never leave the device. Uninstalling the app deletes them.

## Add-on modules

Modules are separate apps you choose to install. Each asks for its own permissions and is covered
by its own privacy policy. The app never reads a module's data and a module cannot read your
notifications.

## Permissions

- **Notification access**: read notifications and media sessions so they can be shown in the
  island.
- **Accessibility service**: draw the island and learn which app is in the foreground. Window-state
  events only; screen content is not retrieved.
- **Nearby devices**: optional; shows the name of your connected earbuds.
- **Internet**: used by Software Update and live team-logo lookups only.

Uninstalling the app removes its settings, cached data and Inbox.
