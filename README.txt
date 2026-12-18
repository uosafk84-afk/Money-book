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

PURE PROFIT AND SHARES (version 22, Overview tab)
- Pure profit = profit - expenses, for every day and every month.
- 3% of the pure profit is set aside for each of two names (Saida and Amma). Names and the percentage can be changed in the "Shares from pure profit" card.
- The Days table shows Pure profit and both shares for each day. The "Each month" table shows profit, expense, pure profit, both shares and what is left for you.
- A day or month with a loss has no shares. Shares do not change cash on hand, which is only what you type.

PURE PROFIT RULE (version 23, Overview tab)
- Pure profit = profit - Star Shop rent - Star Shop expenses. Only those two are deducted. Other expenses you enter in MoneyBook are not part of it.
- If a day has no rent written in Star Shop, 200 is deducted automatically. The same for expenses. If a number is written, that number is deducted. The 200 amounts can be changed in the "Shares from pure profit" card.
- The automatic amounts apply only to days that have a profit or a rent/expense record.
- You can type over rent and expenses in the Days table. Automatic values show in grey italics. A day you edit stops being updated from Star Shop.
- The two shares (3% each) come from the pure profit, for every day and every month.

UPDATE (version 24)
- The automatic deduction is now 100 for rent and 100 for expenses, so 200 a day in total.
- An empty day also gets the automatic 200 deducted (pure profit for that day is then -200 and has no shares).
- Days before your first Star Shop record are not counted. Future days are not counted.
- A rent or expenses number written in Star Shop (or typed in the Days table) is used instead of the automatic 100.

UPDATE (version 25)
- Shares are now taken from every day's pure profit, including losses. An empty day (-200) gives each name -6 (3%), and the monthly shares add up the same way.

SHARE PAYMENTS (version 26, Overview tab)
- "Share payments" card: for each payment you give to Saida or Amma, add a row with date, name, amount and description. Rows are editable and can be removed.
- The table above it shows, for each name, Earned (their 3% shares from the start date until today, minus days included), Paid, and Left to give (Earned - Paid). Overpaying shows a minus number.
- The total Left to give is subtracted from Overall wealth (own row, red dot), the car plan and Saved so far. It is never part of your profit.
- "Count shares from" date and "Zero the shares now" button (tap twice) are in the "Shares from pure profit" card. Days before the date show 0 shares and earlier payments stop counting. Nothing is deleted.
- The start date is set to the day you first open this version.

SEPARATE DATES FOR EACH NAME (version 27)
- Saida and Amma each have their own "counts from" date and their own Zero button in the "Shares from pure profit" card.
- Each name's shares in the Days and Each month tables, Earned, Paid and Left to give follow that name's own date. A payment dated before that name's date is not counted for that name.
- Existing dates carry over to both names the first time you open this version.

UPDATE (version 28)
- The Zero buttons were removed. Each name keeps their own "counts from" date, and shares start from that date.
- The "Each month" table now reads from the oldest month at the top to the newest at the bottom.
- Left to give = Earned - Paid. Enter each payment you make in Share payments and the rest is what you still owe them.

UPDATE (version 29)
- "Each month" table is now grouped by year. The current year shows by default with a "Total <year>" row at the bottom. Tap the small "Past years" button (top right of the card) to show every earlier year, each in its own block with its own total. Tap again to hide.
- Share payments: every payment now has a round red ✕ button on its left. Tap it and confirm to remove that payment. Payments are shown as small cards so nothing is hidden off-screen.
- Saida is shown in green and Amma in purple/pink everywhere: Days table, Each month table, Share payments, and the names in the settings card.
