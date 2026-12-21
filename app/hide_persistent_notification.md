---
layout: app_layout.njk
title: Hide Persistent Notification — Ibrahim Al-Alali
appName: Hide Persistent Notification
icon: hide+persistent+notification+icon.png
packageName: com.iboalali.hidepersistentnotifications
tagline: Pick a persistent notification and keep it hidden for as long as the app is installed.
# See the App screenshots notes in CLAUDE.md. Variants live in
# media/screenshots/hide_persistent_notification/ and come from
# tools/make_screenshots.py.
screenshots:
  - file: home
    alt: The home screen listing the notifications the app is managing, with a button to add another
  - file: add
    alt: The Select a Notification screen, choosing which of the current notifications to hide
  - file: history
    alt: The hiding history, listing each notification with how long it was hidden and when
  - file: settings
    alt: Settings, with theme and language options, battery optimization guidance, and a control to show all hidden notifications
---

{% highlights %}
- **Heads up: the app is going free with an optional in-app purchase.** If you already bought it, open the Settings screen and sign in so your purchase carries over and you keep every premium feature for free, no second purchase needed.
- Use on-device assistants like Gemini to list, hide, or show notifications by voice, without opening the app (Android 16+)
- New "Contact developer" option in About opens your email app
{% endhighlights %}


## Changelog
### Version 2.4:
* ➕ On Android 11 and older, menus, dialogs and the bottom bar use the app's colors
* 🔨 Fixed a crash when a notification arrived just as the background service stopped
* 🔨 Fixed a crash during Android's automatic backup

### Version 2.3:
* ➕ New languages: Dutch, Chinese (Simplified), Malay and Tamil
* ➕ Home warns you when notification access is off, with a button to the setting that turns it back on
* ➕ On large screens, drag a notification onto Home to hide it
* 🛠️ On large screens, History, Settings, About and Licenses open as a card you can swipe down to close
* 🔨 Backup works again: hidden notifications and settings come back after a reinstall or on a new phone
* 🔨 A notification you show again is no longer hidden again later that day
* 🔨 Showing a hidden notification works even while the notification service isn't running
* 🔨 The update bar no longer gets stuck on "Downloading"
* 🔨 Errors in the notification service no longer crash the app or stop the hiding
* 🔨 Fixed crashes when tapping back twice quickly or opening a link without a browser
* 🔨 Dialogs stay open when you rotate the screen, and TalkBack names the icon-only buttons

### Version 2.2:
* ➕ Use on-device assistants like Gemini to list, hide, or show notifications by voice, without opening the app (Android 16+)
* ➕ New "Contact developer" option in About opens your email app, with the address and subject filled in
* ➕ If you bought the app before it went free, the sign-in that carries your purchase over is now pointed to from a bar on every screen, and Settings no longer opens a dialog about it when you go in
* 🛠️ The Licenses screen credits every bundled library, and every entry links to its project
* 🔨 Hiding history shows a real duration ("6 hr, 12 min") instead of a stopwatch reading
* 🔨 Buttons in a scrolled list no longer stop responding to taps
* 🔨 The Other apps list in About keeps its highlights, and its animated label costs less battery

### Version 2.1:
* ➕ App now available in German, Arabic, Spanish & Russian. Pick your language in Settings (Android 13+)
* ➕ Theme option: light, dark, or follow system, with a smooth color transition
* ➕ Subtle haptic feedback on taps and toggles across the app
* ➕ Tablet and foldable support, with side-by-side panes on large screens
* 🛠️ Faster startup and smoother scrolling
* 🛠️ The About → Other apps list now updates automatically, works offline, and adds Install/Open/Website buttons
* 🛠️ Media notifications no longer appear in the selection screen, since the app can't reliably hide them

### Version 2.0:
* ✨ Completely rewritten with modern technologies
* ➕ In-app updates: install the latest version right from the app
* ➕ Privacy setting to opt out of anonymous analytics
* ➕ Better layouts for tablets and large screens
* ➕ Support for Android 17
* 🔨 Fixed a startup crash
* 🔨 Fixed permission status not refreshing after leaving settings

### Version 1.8.1:
* ➕ Support for Android 16
* ➕ Added German translation
* 🔨 Fixed spelling

### Version 1.7:
* ➕ Support for Android 15

### Version 1.6:
* ➕ Support for Android 13
* ➕ Option to include all data from the notification in the logs, even if it might be sensitive
* 🔨 Fixed a bug were a Notification will not be hidden after selecting it
* ✨ Reduced app download size in half

### Version 1.5:
* ✨ More update to the design, closer to Material You, but no dynamic colors (yet 😉)
* ➕ Better handling of showing hidden notification, no restart needed
* ➕ History of hiding notification has been added, accessible via Settings

### Version 1.4: 
* ✨ Updated the design of the app to be more modern
* 🔧 Updated logic to better handle the notification
* 🔨 Fixed not being able to load apps name and icons on Android 11
* 🔨 Various bug fixes

### Version 1.3.1: 
* 🔧 Added a way to go to the "Battery Optimization" settings screen to remove this app from it. This will help keep the notification hidden, and may reduce battery drain

### Version 1.3: 
* 🔨 Fixed crashing bug 
* 🔧 Added the ability to send the developer the currently available notification for analysis, to help improve the app

### Version 1.2:
* 🔧 Added support for Android 10 and 11

### Version 1.1.4: 
* ✨ Added support for edge-to-edge gesture navigation 
* 🔧 Updated dependencies

### Version 1.1.3: 
* 🔨 Fixed hiding notification reliability

### Version 1.1.2: 
* 🔧 Migrated to a database system for the saved data
* 🔨 Fixed a few bugs 
* 🔧 Improved performance

### Version 1.0.3: 
* 🔧Added better detection for persistent notification

### Version 1.0.2: 
* 🔨Fixed scrolling repeatedly down if a notification(s) update in a high frequency

### Version 1.0.1:
* 🔧Added some clarification text
* 🔨Changed the wording of some dialogs
* 🔨Removed unnecessary code

### Version 1.0.0:
* ✨ Initial Release

## Privacy Policy

See the [Hide Persistent Notification privacy policy](/app/hide_persistent_notification/privacy/).
