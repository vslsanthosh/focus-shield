# focus-shield
**Privacy Policy for Focus Shield**

*Last updated: June 1, 2025*

**Overview**

Focus Shield is a Chrome Extension that helps users block distracting websites on a weekly schedule. We are committed to protecting your privacy. This policy explains what data the extension accesses and how it is handled.

---

**Data We Collect**

Focus Shield does NOT collect, transmit, or share any personal data with any third party, including Anthropic or the developer.

The following data is stored **locally on your device** and synced across your own Chrome-signed-in devices only via Google's Chrome Sync infrastructure:

- The list of websites you choose to block
- Your weekly block schedule (days and time slots)
- Blocked attempt counts (number of times a blocked site was accessed)

This data never leaves your Google account's sync storage. The developer has no access to it.

---

**Data We Do NOT Collect**

- No browsing history
- No personal information (name, email, age, location)
- No cookies or tracking data
- No financial information
- No health information
- No user communications

---

**Permissions Explained**

| Permission | Why it's needed |
|---|---|
| `storage` | Save your schedule and block list to Chrome Sync |
| `tabs` | Check the active tab URL against your block list |
| `alarms` | Periodically re-check if the active tab should be blocked |
| `webNavigation` | Detect navigation in single-page apps (YouTube, Reddit, etc.) |
| `declarativeNetRequest` | Foundation for rule-based blocking |
| `host_permissions` | Compare any URL against your personal block list locally |

---

**Third-Party Services**

Focus Shield does not use any third-party analytics, advertising, or tracking services. No data is sent to any external server.

---

**Data Retention**

All data is stored in `chrome.storage.sync` and is controlled entirely by you. You can clear all data at any time by:
- Using the **Export then Clear** option in the extension settings, or
- Removing the extension from Chrome, which deletes all associated storage

---

**Children's Privacy**

Focus Shield is designed in part to help parents manage screen time for children. The extension does not knowingly collect any data from children or adults. All schedule and block list data remains within the user's own Google account.

---

**Changes to This Policy**

If this policy changes, the updated version will be published at the same URL with a new effective date. Continued use of the extension after changes constitutes acceptance.

---
