# Lindsayy Laundry Automation

An n8n order logging and sales reporting automation for a small laundry shop. When a customer drops off laundry, the owner types the order into a Telegram bot. n8n saves it to Google Sheets with an auto-generated Order No, date, and price. The owner also gets a daily summary and a monthly report on Telegram, and can check the current month at any time with `/report`.

> This is not a full order management system. It logs orders and reports sales. It does not track order status, notify customers, or record payments (see [Possible improvements](#possible-improvements)).

## Features

- **Order logging**: the owner types the customer's order as one message: `Name, Kilo, Service, Address`
- **Auto-record**: every order gets an Order No, Date, and Price, and is saved to Google Sheets right away
- **Confirmation**: the bot replies with "New Order Logged" and the saved details, so the owner can check them
- **Duplicate guard**: if the same order (same date, name, kilo, and address) was just logged, the bot warns and does not save it again
- **Month-to-date report**: send `/report` to get the current month's totals so far (not saved to the sheets)
- **Daily summary**: every day at 9 PM, the owner gets orders, total kilos, and total sales for the day
- **Monthly report**: on the 1st of each month, the owner gets a summary of the previous month
- **History**: daily and monthly summaries are also logged in their own sheet tabs

## Workflows

| File | n8n name | What it does |
|------|----------|--------------|
| `order_logs.json` | order logs | Telegram bot: takes the order the owner types, saves it, answers `/start` and `/report` |
| `Laundry_reports.json` | Laundry reports | Daily (9 PM) and monthly (1st of the month) reports |

### Orders flow (`order_logs.json`)

```
Telegram Trigger -> If (text == /start ?)
  true  -> Send a text message (welcome)
  false -> If1 (text == /report ?)
     true  -> Get row(s) in sheet (Sheet1)
           -> Code in JavaScript (count this month's orders)
           -> Send a text message2 (month-to-date report)
     false -> Edit Fields (split the message)
           -> Edit Fields1 (Order No, Date, Price)
           -> Get row(s) in sheet1 (Sheet1)
           -> Code in JavaScript1 (duplicate check)
           -> If2 (duplicate ?)
                true  -> Send a text message3 (warning, not saved)
                false -> Append row in sheet (Laundry Orders)
                      -> Send a text message1 (New Order Logged)
```

### Reports flow (`Laundry_reports.json`)

```
Schedule Trigger (daily, 9 PM)
  -> Get row(s) in sheet (Sheet1)
  -> Code in JavaScript (count today's orders)
  -> Append row in sheet (Daily Summary)
  -> Send a text message (to the owner)

Schedule Trigger1 (monthly, day 1, 11:59 PM)
  -> Get row(s) in sheet1 (Sheet1)
  -> Code in JavaScript1 (count last month's orders)
  -> Append row in sheet1 (Monthly Reports)
  -> Send a text message1 (to the owner)
```

Every report reads orders from **Sheet1 only**. The Daily Summary and Monthly Reports tabs are written to, never read.

## Requirements

- [n8n](https://n8n.io) (n8n Cloud recommended, since the Telegram Trigger needs a public HTTPS URL)
- A Telegram bot created with [@BotFather](https://t.me/BotFather)
- A Google account for Google Sheets
- Your own Telegram Chat ID (for the reports)

## Setup

### 1. Create the Telegram bot

1. Open @BotFather and send `/newbot`.
2. Choose a name and a username ending in `bot`.
3. Copy the API token. **Never commit or share it.** If it is ever exposed, send `/revoke` to BotFather.

### 2. Create the Google Sheet

Create one Google Sheets file (not `.xlsx`) with three tabs. Row 1 of each tab must contain these exact headers:

**Sheet1** (orders)

| Order No | Date | Name | Kilo | Service | Address | Price | Status | Chat ID |
|---|---|---|---|---|---|---|---|---|

**Daily Summary**

| Date | Orders | Total Kilos | Total Sales |
|---|---|---|---|

**Monthly Reports**

| Month | Orders | Total Kilos | Total Sales | Average Per Order |
|---|---|---|---|---|

Set the **Date** column in Sheet1 to **Format > Number > Plain text**, so it stays as `yyyy-MM-dd`. The reports read the `Date`, `Kilo`, `Price`, `Name`, and `Address` columns by name, so do not rename them.

### 3. Import the workflows

In n8n, go to **Workflows > Import from file** and import both JSON files.

These exports are sanitized. Credentials, IDs, and webhook IDs were removed, so fill in the following.

### 4. Fill in the placeholders

| Placeholder | Where | Replace with |
|---|---|---|
| `YOUR_SHEET_ID` | All Google Sheets nodes (both workflows) | The ID of your Google Sheet (the long string in its URL) |
| `YOUR_CHAT_ID` | Both Telegram nodes in `Laundry_reports.json` | Your own Telegram Chat ID |

The sheet nodes select tabs by name (`Sheet1`, `Daily Summary`, `Monthly Reports`). If you named your tabs differently, update them in the nodes.

### 5. Add credentials

- **Telegram:** in any Telegram node, create a new credential and paste your bot token. Then select it in every Telegram node, including the Telegram Trigger.
- **Google Sheets:** in any Google Sheets node, sign in with Google (tick **Select all** on the permissions screen) using the account that owns the sheet. Then select it in every Google Sheets node.

Changing a credential on an Append row node can clear its column values. If that happens, re-enter them in **Expression** mode (the `Status` value is plain text):

**Append row in sheet** in `order_logs.json` (Sheet1):

| Column | Value |
|---|---|
| Order No | `{{ $json.orderNo }}` |
| Date | `{{ $json.date }}` |
| Name | `{{ $json.name }}` |
| Kilo | `{{ $json.kilo }}` |
| Service | `{{ $json.service }}` |
| Address | `{{ $json.address }}` |
| Price | `{{ $json.price }}` |
| Status | `Received` |
| Chat ID | `{{ $json['Chat ID'] }}` |

**Append row in sheet** in `Laundry_reports.json` (Daily Summary):

| Column | Value |
|---|---|
| Date | `{{ $json.date }}` |
| Orders | `{{ $json.orders }}` |
| Total Kilos | `{{ $json.kilos }}` |
| Total Sales | `{{ $json.sales }}` |

**Append row in sheet1** in `Laundry_reports.json` (Monthly Reports):

| Column | Value |
|---|---|
| Month | `{{ $json.month }}` |
| Orders | `{{ $json.orders }}` |
| Total Kilos | `{{ $json.kilos }}` |
| Total Sales | `{{ $json.sales }}` |
| Average Per Order | `{{ $json.avg }}` |

### 6. Find your Chat ID

Send a message to the bot from your own Telegram account while the Telegram Trigger is listening, then read `message.chat.id` from the output. This is the owner's Chat ID. The owner must also send `/start` to the bot at least once, otherwise Telegram will not let the bot message them.

### 7. Set the timezone and schedules

In **both** workflows, open **Settings > Timezone** and choose your timezone (for example `Asia/Manila`). Otherwise "today" and the schedule times will be off. The daily report compares each order's Date with today's date, and `/report` and the order Date also use the current date.

The daily trigger runs at 9 PM. The monthly trigger runs on day 1 at 11:59 PM. Change the hour in the Schedule Trigger nodes if you prefer another time.

### 8. Publish

Publish both workflows so they run while n8n is closed. Only one workflow can listen to a bot's Telegram Trigger at a time, so unpublish any older copy first.

## Usage

**Owner:** send `/start` to see the instructions. Then, for each customer, type the order:

```
Juan, 5, wash-dry-fold, Blk 2 Lot 5 subdivision or village
```

The bot saves it to Sheet1 and replies with "New Order Logged" and the Order No, name, kilos, service, total, and address.

To check the current month at any time, send:

```
/report
```

The bot replies with the orders, total kilos, total sales, and average per order for the current month so far, with today's date as "As of". It does not write anything to the sheets. The automatic report on the 1st still covers the previous month.

Notes:
- If you send the same order twice in a row, the bot replies with a duplicate warning and does not save it. If it really is a separate order, add something to the name (for example `Juan 2`).
- The `Chat ID` column in Sheet1 stores the Chat ID of whoever sent the message to the bot. Since the owner types every order, it is the same value in every row. It is not the customer's ID.

### Correcting a wrong order

There is no edit or undo command. Open Sheet1 and edit the row, or delete it if the whole order is wrong. If you change the **Kilo**, change the **Price** too (Kilo x 300), because it does not update by itself. `/report` and the next daily summary read Sheet1, so they will be correct right away. Rows already written to Daily Summary and Monthly Reports must be corrected by hand.

## Pricing

The price is set in the **Edit Fields1** node of the Orders workflow. The default is 300 per kilo:

```js
{{ Number($json.kilo) * 300 }}
```

Change `300` to your own rate. Price must be the **total for the whole order**, because the reports add up the Price column as total sales.

With a minimum charge:

```js
{{ Math.max(Number($json.kilo) * 300, 150) }}
```

A different price per service:

```js
{{ Number($json.kilo) * (
  {'wash':40,'dry':30,'fold':20,'wash-dry-fold':60}
  [$json.service.toLowerCase()] ?? 0
) }}
```

If the service is not recognized, the Price will be 0.

## Testing

**Orders:** click **Execute workflow**, then send `/start`, a sample order, the same order again (you should get the duplicate warning), and `/report`. A new row should appear in Sheet1 only once.

**Reports:** hover over a Schedule Trigger and click its play button to run only that flow. The daily report needs at least one order dated today. The monthly report counts the **previous** month, so it returns zeros on a new system. To test it, temporarily replace both `$now.minus({ months: 1 })` with `$now`, then change it back.

Each test run of a report adds a row to its history tab. Delete the test rows afterward (keep Row 1).

## Troubleshooting

| Problem | Fix |
|---|---|
| `{{ }}` shows as plain text or is blank in a message | Set the field to **Expression** mode, not Fixed |
| Expression shows `[undefined]` | Execute the workflow first, and check the node's connections. Nodes placed after an Append row do not receive the Code output, so read the Code node by name, for example `$('Code in JavaScript1').item.json.month` |
| Google Sheets node shows "Forbidden" | Pick or create a Google Sheets credential for the account that owns the sheet, tick **Select all**, and re-select the Document and Sheet. Re-enter the Append row column values if they were cleared |
| Append row fails with "column not found" | Type the exact headers in Row 1 of the destination tab |
| `/report` shows zeros | Normal at the start of a month. Otherwise check that its Get row(s) node reads **Sheet1** and that Date is `yyyy-MM-dd` plain text |
| `/report` is saved as an order | The false output of `If` must go to `If1`, and the false output of `If1` must go to `Edit Fields` |
| Duplicate orders are still saved | The `If2` node must sit between `Code in JavaScript1` and `Append row in sheet`, with only its false output connected to Append row |
| Daily summary is lower than expected | It is a snapshot of the sheet at 9 PM. Orders added after it ran are not included |
| No report arrives | Publish the workflow, and make sure the owner has sent `/start` to the bot |
| Reports run at the wrong time | Set the workflow timezone |

## Limitations

- The bot is meant for the owner, but it does not check who is messaging it. Anyone who finds the bot's username can log an order. Keep the username private, or add a Filter node that only allows your Chat ID.
- Customers are not contacted by the bot. Only the owner uses it.
- No input validation: a badly formatted order (missing comma, no kilo) may cause an error or save wrong data.
- The duplicate guard only compares the new order with the last 3 rows of Sheet1, on the same date. A repeat of an older order, or on another day, is saved normally.
- Order No is built from the date and the last four digits of the Telegram update ID. Duplicates are unlikely but not impossible.
- Status always starts as `Received`. Changing it is manual in the sheet.
- Wrong orders are corrected by hand in the sheet (see above).
- `/report`, the monthly report, and the duplicate check expect the Date column to be `yyyy-MM-dd` text. The daily report also accepts other date formats.
- `/report` only replies in Telegram. The Monthly Reports tab still gets one row per month.
- Reports go to one Chat ID only. To share them, use a Telegram group and its Chat ID.
- Running the daily flow twice in one day writes two rows to Daily Summary.
- Only one Telegram Trigger is allowed per bot.

## Possible improvements

- Owner-only Filter node after the Telegram Trigger
- Input validation with a helpful reply when the format is wrong
- An `/undo` command that deletes the last logged order, and a way to edit an order through the bot
- Order status tracking (Washing, Ready for pickup, Picked up)
- Customer notifications. Telegram Chat ID cannot be used for this, so it would need a Contact No column and SMS or Messenger
- Payment tracking (GCash / Maya)
- Unclaimed laundry reminders
- Error alerts through an Error Trigger workflow
