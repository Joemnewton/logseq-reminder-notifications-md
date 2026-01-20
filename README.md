# 🔔 Reminder Notifications (Markdown)

> **Desktop + in-app reminders for scheduled blocks living in Logseq's Markdown/file-based graphs.**
> Works anywhere Markdown graphs run: Desktop, Web, and Mobile clients.

[![Version](https://img.shields.io/badge/version-1.4.0-blue.svg)](https://github.com/Joemnewton/logseq-reminder-notifications-md)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](./LICENSE)

## ✨ Feature Highlights

| Feature | Description |
| --- | --- |
| 🖥️ **Desktop & Mobile Notifications** | Native OS toasts (desktop) + Logseq in-app banners everywhere |
| ⏰ **Multiple Warning Times** | Comma-separated intervals (`15,5,0` = 15 min, 5 min, then at event time) |
| 🌙 **Quiet Hours** | Silence reminders overnight or during focus time |
| 📅 **All-Day Support** | Convert `scheduled:: 2025-10-14` into a reminder at your preferred time |
| 🔄 **Manual Rescan** | `/reminders: rescan` command to force immediate refresh |
| ⚙️ **Configurable Durations** | Customize how long notifications stay on screen |

> **Need the Database build instead?** Use the [DB version of Reminder Notifications](https://github.com/Joemnewton/logseq-reminder-notifications-db).

---

## 🎯 Compatibility Cheat Sheet

| ✅ Supported | ❌ Not Supported |
| --- | --- |
| Logseq Desktop/Web/Mobile using **Markdown/file-based graphs** | Logseq Database (DB) graphs |
| `/reminders: rescan` command | DB plugin settings or DB-only properties |
| In-app + desktop/mobile notifications | Automatic support for SQLite graphs |

> **💡 Tip:** Markdown graphs are folders of `.md` files you open directly. If your graph path ends in `db.sqlite`, you're on the DB format and need the [DB version](https://github.com/Joemnewton/logseq-reminder-notifications-db) instead.

---

## 📸 Screenshots

### Desktop Notification
![Desktop Notification](./screenshots/Desktop_Notification.png)
*Native OS toast notification fired from a scheduled block – works on Windows, macOS, and Linux*

### In-App Notification
![In-App Message](./screenshots/In_App_Notification.png)
*Matching in-app reminder banner when you're already inside Logseq – visible on desktop, web, and mobile*

---

## 🚀 Quick Start

### Installation Methods

#### Method 1: From Marketplace (Recommended when available)
1. Open Logseq and navigate to `Settings → Plugins → Marketplace`
2. Search for "Reminder Notifications"
3. Select the **Markdown** version
4. Click Install

#### Method 2: Load Unpacked (Current method)
1. **Download the plugin**
   ```bash
   git clone https://github.com/Joemnewton/logseq-reminder-notifications-md.git
   ```
   *Or download the ZIP from GitHub and extract it*

2. **Load in Logseq Desktop**
   - Open Logseq
   - Go to `Settings → Plugins → Load unpacked plugin`
   - Select the `logseq-reminder-notifications-md` folder
   - Plugin will appear with 🔔 icon in your toolbar

3. **First-time setup**
   - The plugin activates automatically on Markdown graphs
   - Configure settings: `Settings → Plugins → Reminder Notifications`
   - Test with a sample reminder (see [Using Reminders](#-using-reminders))

### 📱 Mobile & Web Setup

#### Mobile (iOS/Android)
1. **Sync your plugin folder** to your device:
   - **iCloud/iCloud Drive**: Place plugin in your synced Logseq plugins folder
   - **Dropbox/Google Drive**: Ensure the plugins folder syncs to mobile
   - **Git**: Clone/pull on device using Working Copy (iOS) or similar

2. **Enable in Logseq Mobile**:
   - Open your Markdown graph in Logseq mobile
   - Go to `Settings → Plugins`
   - The plugin should auto-load if in the correct plugins directory
   - If not, use "Load unpacked plugin" and navigate to the folder

3. **Configure notifications**:
   - **iOS**: Grant notification permissions when prompted
   - **Android**: Enable notifications in system settings if blocked
   - Test with a near-term reminder

#### Web (Logseq Web App)
1. **Sync your graph** (including plugins folder) to your cloud storage
2. **Open graph in web app**: Go to [logseq.com](https://logseq.com) and open your synced graph
3. **Load plugin**: Navigate to `Settings → Plugins → Load unpacked plugin`
4. **Note**: Desktop notifications work in modern browsers (Chrome, Edge, Firefox)

---

## 📝 Using Reminders

### Recommended Format (Markdown Graphs)

The most reliable format for Markdown graphs:

```markdown
- Prep project retro
  scheduled:: 2025-02-10 15:00
```

### Journal Style (Classic Logseq)

Classic org-mode style also supported:

```markdown
SCHEDULED: <2025-02-10 Mon 15:00> Prep project retro
```

### All-Day Events

For events without a specific time, the plugin can create reminders at your preferred time:

```markdown
- Annual review
  scheduled:: 2025-12-31
```

Enable "All-day reminders" in settings and set your preferred notification time (e.g., 09:00).

### Manual Rescan

Force the plugin to check all blocks immediately:

- **Slash command**: `/reminders: rescan`
- **Command palette**: Press `Ctrl/Cmd + Shift + P` and type "Reminder Notifications → Rescan now"

Use this after:
- Creating multiple new scheduled blocks
- Importing content with scheduled items
- Suspecting the plugin missed an update

---

## ⚙️ Settings Reference

Access all settings at `Settings → Plugins → Reminder Notifications`

| Setting | Description | Default | Notes |
| --- | --- | --- | --- |
| **Default reminder intervals** | Comma-separated minutes before event | `15,5,0` | Sorted automatically. Example: `30,15,5,0` for 4 warnings |
| **Enable all-day reminders** | Convert date-only schedules to timed reminders | ✅ Enabled | Requires "All-day reminder time" to be set |
| **All-day reminder time** | Time to trigger for all-day events | `09:00` | 24-hour format (HH:MM) |
| **Polling interval** | How often to check for upcoming reminders (seconds) | `10` | Range: 10-300. Lower = more responsive, higher = less CPU |
| **Daily rescan hour** | Force full graph rescan at this hour | `3` (3 AM) | 24-hour format. Ensures no reminders are missed |
| **Quiet hours start** | Begin silencing notifications | None | 24-hour format (HH:MM). Example: `22:00` |
| **Quiet hours end** | Resume notifications | None | Example: `07:00` for 10 PM - 7 AM quiet period |
| **In-app notification duration** | How long in-app banners stay visible (seconds) | `30` | Increased from 8s in v1.3.0 |
| **Desktop notification duration** | How long OS toasts stay visible (seconds) | `30` | Increased from 10s in v1.3.0 |
| **Overdue notification duration** | How long overdue alerts stay visible (seconds) | `60` | Increased from 30s in v1.3.0 |
| **Enable debug logging** | Output detailed logs to console | ❌ Disabled | Enable when troubleshooting issues |

### Tips for Settings
- **Interval optimization**: Use `60,30,15,5,0` for important events, or just `0` for minimal interruption
- **Quiet hours**: Perfect for `22:00` to `07:00` to avoid overnight disturbances
- **Polling**: Keep at `10-30` seconds for best balance of responsiveness and performance

---

## 🍎 macOS Notification Testing (Fresh Installs)

macOS has strict notification permissions that can cause confusion on first install.

### First-Time Setup on macOS

1. **Install the plugin** (see [Quick Start](#-quick-start))
2. **Create a test reminder** 2-3 minutes in the future:
   ```markdown
   - Test notification
     scheduled:: 2025-01-20 14:35
   ```
3. **Wait for the first notification** to trigger
4. **macOS will prompt** for notification permission – **Click "Allow"**

### If You Don't See Notifications

#### Check System Preferences
1. Open **System Settings → Notifications**
2. Find **Logseq** in the app list
3. Ensure notifications are **Enabled**
4. Set alert style to **Banners** or **Alerts** (not "None")
5. Enable **Sounds** if desired

#### Enable Debug Mode
1. In Logseq, go to `Settings → Plugins → Reminder Notifications`
2. Enable **"Enable debug logging"**
3. Open Developer Console:
   - `Help → Toggle Developer Tools` (or `Ctrl/Cmd + Shift + I`)
4. Watch for notification lifecycle events when a reminder triggers:
   ```
   [Reminder] Notification created: Test notification
   [Reminder] Notification shown
   [Reminder] Notification clicked (if you click it)
   ```

#### Test Desktop Notifications Manually
Open the browser console and run:
```javascript
new Notification("Test", { body: "If you see this, notifications work!" })
```

If this doesn't show, the issue is OS permissions, not the plugin.

### Common macOS Issues

| Problem | Solution |
| --- | --- |
| No prompt on first notification | Create another reminder and wait. macOS only prompts on first actual notification attempt |
| Permission denied in console | Go to System Settings and manually enable for Logseq |
| Notifications disappear too quickly | Increase "Desktop notification duration" in plugin settings |
| No sound | Enable sounds in System Settings → Notifications → Logseq |

---

## 🛠️ Comprehensive Troubleshooting

### No Notifications Appearing

#### 1. Verify Graph Format
- **Check**: Is this a Markdown graph?
  - Open your graph folder – do you see `.md` files?
  - Or do you see a single `db.sqlite` file?
- **Fix**: If DB format, install the [DB version](https://github.com/Joemnewton/logseq-reminder-notifications-db)

#### 2. Check Scheduled Block Format
- **Correct formats**:
  ```markdown
  scheduled:: 2025-02-10 15:00
  ```
  or
  ```markdown
  SCHEDULED: <2025-02-10 Mon 15:00>
  ```
- **Common mistakes**:
  - ❌ `schedule:: 2025-02-10` (typo: should be `scheduled`)
  - ❌ `scheduled: 2025-02-10` (single colon)
  - ❌ `scheduled:: 2025-02-10T15:00:00Z` (ISO format not supported)

#### 3. Enable Debug Logging
- Go to `Settings → Plugins → Reminder Notifications`
- Enable **"Enable debug logging"**
- Open Developer Console (`Ctrl/Cmd + Shift + I`)
- Run `/reminders: rescan`
- Look for parsing errors or warnings

#### 4. Check System Time & Timezone
- Ensure your OS clock is correct
- Verify timezone matches your location
- Restart Logseq after timezone changes

### Getting Duplicate Notifications

#### Cause 1: Multiple Polls Before Dismissal
- **Solution**: Increase polling interval to 20-30 seconds in settings

#### Cause 2: Clock Skew
- **Solution**: Sync your system clock with internet time servers

#### Cause 3: Multiple Plugin Instances
- **Solution**: Check if you accidentally loaded the plugin twice in `Settings → Plugins`

### Notifications Fire at Wrong Time

#### Check Block Timezone
- Logseq uses your system timezone
- If you created a block in a different timezone, adjust manually

#### Verify 24-Hour Format
- Plugin expects times in 24-hour format: `15:00` not `3:00 PM`

### Quiet Hours Not Working

1. **Verify format**: Both start and end times must be set (e.g., `22:00` and `07:00`)
2. **Check timezone**: Quiet hours use your system time
3. **Enable debug logging**: Check console for "Quiet hours active" messages

### Mobile-Specific Issues

#### iOS Notifications Not Showing
1. Go to iOS **Settings → Notifications → Logseq**
2. Ensure **Allow Notifications** is ON
3. Set **Alert Style** to "Banners" or "Alerts"

#### Android Notifications Not Showing
1. Go to Android **Settings → Apps → Logseq → Notifications**
2. Enable notification permissions
3. Check "Do Not Disturb" isn't blocking Logseq

### Web App Limitations
- **Browser notifications**: Require HTTPS and user permission
- **Background tabs**: May delay notifications when tab isn't active
- **Mobile browsers**: Often don't support desktop notifications – use Logseq mobile app

---

## 🔧 Development & Architecture

### Technical Overview

**Plugin Type**: Client-side JavaScript plugin for Logseq (Markdown graphs)

**Key Components**:
- **Datascript queries**: Uses `:block/content` and `:block/scheduled` to find scheduled blocks
- **Polling mechanism**: Checks graph at configurable intervals (default: 10s)
- **Notification API**: Uses Web Notifications API for desktop + Logseq's `logseq.UI.showMsg` for in-app
- **State management**: Tracks fired reminders in localStorage to prevent duplicates

### Architecture Highlights

```
┌─────────────────┐
│  Logseq Graph   │ (Markdown .md files)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Datascript Query│ (:block/scheduled property)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Parser & Filter │ (parseScheduledDateTime)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Reminder Queue  │ (checks against current time + intervals)
└────────┬────────┘
         │
         ├────────────────┐
         ▼                ▼
  ┌──────────┐    ┌──────────────┐
  │ Desktop  │    │   In-App     │
  │  Toast   │    │   Banner     │
  └──────────┘    └──────────────┘
```

### File Structure

```
logseq-reminder-notifications-md/
├── index.js              # Main plugin logic (all-in-one file)
├── package.json          # Plugin metadata
├── manifest.json         # Logseq plugin manifest
├── icon.svg              # Plugin icon
├── README.md             # This file
└── screenshots/          # Demo images
    ├── Desktop_Notification.png
    └── In_App_Notification.png
```

### Development Setup

**Prerequisites**: Node.js (optional – only if adding build tools)

```bash
# Clone the repository
git clone https://github.com/Joemnewton/logseq-reminder-notifications-md.git
cd logseq-reminder-notifications-md

# No build step required – plain JS
# Load directly in Logseq as unpacked plugin
```

### Key Functions

| Function | Purpose |
| --- | --- |
| `parseScheduledDateTime()` | Parses both `scheduled::` and `SCHEDULED:` formats |
| `shouldFireReminder()` | Determines if a reminder should trigger based on intervals |
| `isWithinQuietHours()` | Checks if current time falls in quiet hours |
| `showDesktopNotification()` | Creates OS-level notification with lifecycle tracking |
| `scanForReminders()` | Main query loop that checks graph for scheduled blocks |
| `rescanReminders()` | Manual rescan triggered by slash command |

### Making Changes

1. **Edit `index.js`** with your changes
2. **Reload plugin** in Logseq:
   - `Settings → Plugins → Reminder Notifications → Unload`
   - `Settings → Plugins → Load unpacked plugin` (select folder again)
3. **Test**: Create a reminder 2 minutes in the future and verify behavior
4. **Enable debug logging** to see console output

### Contributing

We welcome contributions! Please:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/my-new-feature`
3. **Make your changes** and test thoroughly
4. **Commit**: `git commit -am 'Add new feature'`
5. **Push**: `git push origin feature/my-new-feature`
6. **Submit a Pull Request**

**Areas for contribution**:
- Additional notification sounds
- Custom notification templates
- Snooze functionality
- Recurring reminders
- Integration with calendar APIs

### Testing Checklist

Before submitting PRs, verify:

- [ ] Plugin loads without errors
- [ ] Notifications fire at correct times
- [ ] Multiple intervals work (e.g., `30,15,5,0`)
- [ ] Quiet hours properly silence notifications
- [ ] All-day reminders trigger at set time
- [ ] Manual `/reminders: rescan` works
- [ ] Settings changes persist across reloads
- [ ] No console errors in production mode
- [ ] Works on target platform (desktop/mobile/web)

---

## ❓ FAQ

### Q: Can I use this with Logseq Database graphs?
**A**: No, this version is Markdown-only. Use the [DB version](https://github.com/Joemnewton/logseq-reminder-notifications-db) for DB graphs.

### Q: Why aren't my all-day events notifying?
**A**: Ensure "Enable all-day reminders" is ON and "All-day reminder time" is set in settings.

### Q: Can I set different intervals for different blocks?
**A**: Not currently. The plugin uses global intervals from settings. This may be added in a future version.

### Q: Do notifications work when Logseq is closed?
**A**: No, the plugin requires Logseq to be running. It's a client-side plugin, not a background service.

### Q: Can I snooze notifications?
**A**: Not yet, but it's on the roadmap. You can manually reschedule the block for now.

### Q: How do I uninstall?
**A**: Go to `Settings → Plugins → Reminder Notifications` and click "Uninstall" or "Remove".

---

## 🗓️ Changelog

### v1.4.0 (2025-01-20)
- ✨ Increased default in-app notification duration from 8s to 30s
- ✨ Increased default desktop notification duration from 10s to 30s
- ✨ Increased default overdue notification duration from 30s to 60s
- ⚙️ Added configurable notification duration settings
- 🐛 Added enhanced debugging for macOS notification issues
- 🔧 Added event listeners to track notification lifecycle (show, click, close, error)

### v1.3.0
- ✨ Added settings GUI with intuitive controls
- ⏰ Improved interval parsing and sorting
- 📅 Added all-day reminder support
- 🎨 Updated plugin icon and branding
- 📝 Enhanced documentation

### v1.2.0
- 🌙 Added quiet hours feature
- 🔄 Improved polling mechanism
- 🐛 Fixed duplicate notification issues

### v1.1.0
- ⚡ Initial public release
- 🔔 Desktop and in-app notifications
- ⏰ Multiple warning intervals
- 📱 Multi-platform support

---

## 📄 License

MIT © [Joemnewton](https://github.com/Joemnewton)

See [LICENSE](./LICENSE) file for details.

---

## 🙏 Acknowledgments

- Built for the amazing [Logseq](https://logseq.com) community
- Inspired by the need for reliable reminders in Markdown workflows
- Thanks to all contributors and issue reporters

---

## 🔗 Links

- **Repository**: [github.com/Joemnewton/logseq-reminder-notifications-md](https://github.com/Joemnewton/logseq-reminder-notifications-md)
- **Issues**: [Report a bug or request a feature](https://github.com/Joemnewton/logseq-reminder-notifications-md/issues)
- **DB Version**: [logseq-reminder-notifications-db](https://github.com/Joemnewton/logseq-reminder-notifications-db)
- **Logseq Marketplace**: Coming soon

---

**Made with ❤️ for Logseq users who live in Markdown**
