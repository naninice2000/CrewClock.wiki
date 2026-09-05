| **I** | `Clock-Out Map` | `[Out Map Link]` | Ending Google Maps hyperlink |
| **J** | `Shift Duration`| `8h 0m` | Authoritative elapsed duration |
| **K** | `Status` | `Completed` | Shift completion status |
---
## 9. Troubleshooting & FAQs
### Q: Why do I see "Access Restricted" when trying to sign in?
**A**: CrewClock enforces an invitation-only security policy. Your Gmail address must first be invited by an authorized Restaurant Admin via the Team Management modal (👥) before you can sign in. If you are a restaurant owner starting a new location, click **"Sign Up Your Restaurant with Google"** instead.
### Q: Does Google Apps Script have usage limits?
**A**: Google Apps Script provides **20,000+ free URL fetch calls and executions per day** for standard personal `@gmail.com` accounts, and up to **100,000/day** for Google Workspace accounts. For a typical restaurant running 50 shifts per day, CrewClock consumes less than 0.5% of the daily free quota.
### Q: What if an employee denies location access?
**A**: The app requires GPS permissions to verify physical presence on site. If denied, a helpful message explains how to enable location in their browser settings (iOS: *Settings > Safari > Location*; Android: *Chrome > Site Settings > Location*).
### Q: How do I change my restaurant logo or attendance spreadsheet later?
**A**: Log in as the Admin, click the **Settings icon (⚙️)** in the top header, update your Logo URL or Attendance Script URL, and click **Save Settings**. The changes automatically synchronize to the Central Directory and take effect immediately.
### Q: Can an employee edit the Google Sheet directly?
**A**: No. The Google Sheet is private to the restaurant owner. Employees interact with the spreadsheet exclusively through the Apps Script webhook, meaning they cannot tamper with existing rows, edit formulas, or view salary/time logs of coworkers.
---
*Maintained by the CrewClock Core Team. Built for modern, agile hospitality teams.*