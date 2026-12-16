MONEYBOOK - works offline. Google Drive backup is optional and needs internet only when it syncs.

HOW TO USE
1. Open index.html in Chrome / Edge / Firefox. It works with airplane mode on.
2. Your data is saved inside the browser on this device.

AVAILABLE FUND
- Today tab > "Add fund" = money you already have (cash, savings, deposit, gift).
- Available fund = funds added + profit - spending - debt payments.
- Today tab shows a full breakdown, plus what is left after the debts you still owe.

EXCEL
- History > Export to Excel creates sheets: Funds, Profit, Expenses, Debts, Debt payments.
- History > Restore from Excel reads the same layout (row 1 = titles). Your current data is saved as an automatic copy first.

DAILY SHEET
- Restore from Excel understands a daily sheet: columns Day, Date, Total profit, Expenses, Description (Car cash is ignored).
- Each row becomes that day's profit and expense. A day with profit and expenses 0 just adds profit. Empty description is fine.
- History > Daily table: tap any day to edit amounts, add or remove profit and expenses, and fill missing days.

AUTOMATIC BACKUP
- On the phone: the last 5 copies are kept automatically (History tab). Restore with one tap.
- Google Drive: after a one-time setup, every change is uploaded to MoneyBook-backup.json in your Drive.
  If Google asks you to sign in again (about once an hour), tap anywhere or tap "Back up now".

GOOGLE DRIVE SETUP (one time)
1. Put this folder on a web address (Netlify Drop, GitHub Pages, Cloudflare Pages). Google sign-in does not work from a file.
2. console.cloud.google.com > create project > APIs & Services > Library > enable "Google Drive API".
3. OAuth consent screen: External, add your Gmail as a Test user.
4. Credentials > Create credentials > OAuth client ID > Web application.
   Authorized JavaScript origins = your app address (example https://myname.netlify.app), no slash at the end.
5. Copy the Client ID, paste it in History > Google Drive backup, tap Connect.
The app only sees its own backup file, not the rest of your Drive.

OVERALL WEALTH (Today tab)
- Overall wealth = cash on hand + inventory + money customers owe you - money you owe people.
- Cash on hand is only what you type in MoneyBook. Nothing from the Debts app is added to it, and the Debts app's own cash is not read.
- Inventory is read from the Debts app (quantity x value per unit). It is read-only, like the other sync.
- Green dot = customers who owe you. Red dot = people you owe.
- The car plan and target graph use cash + inventory + owed to you against debts + car price.
- When a customer pays you, their balance drops in the Debts app. Add that money to your cash in MoneyBook yourself (Add fund or Income).

OVERVIEW TAB (new)
- Cash on hand at the top (tap to edit), then Overall wealth, a 7-day profit/expense graph, a Days table (day name, date, profit, expense, description) and two tables: People I owe (red dot) and Owe me (green dot).
- Days, people I owe and customers who owe you fill in automatically from Star Shop and the Debts app on every sync.
- Edits: profit/expense/description per day, cash on hand, and rows you add yourself. Editing a day's profit or expense keeps that day from being overwritten by the next Star Shop sync.
- Rows marked as synced come from the Debts app and refresh by themselves.

OVERVIEW TAB, FINAL (version 19)
- Hero card: Cash on hand (tap to edit, wealth updates as you type) with tiles for Owed to me, I owe and Inventory.
- Overall wealth card with a bar showing cash, inventory and money owed to you, and a red line for what you owe.
- Inventory table (view only, product / qty / each / total) read from the Debts app; its total is counted in overall wealth.
- Last 7 days graph, Days table, and separate full-width tables for People I owe and People who owe me (Source column: Synced or Mine).

CASH ON HAND (version 20)
- Cash on hand is only the number you type in the Overview tab. It is never changed by profit, expenses, debts or any sync.
- The first time you open version 20, it starts from your current available fund once, then it is only what you type.
- Today's Available fund, Overall wealth, Free after debts and the car plan all follow this typed cash (version 21).
- Adding an expense or fund on the Today tab no longer changes cash on hand by itself. Type the new cash number in Overview.
