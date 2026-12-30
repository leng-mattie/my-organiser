# Testing checklist — My Organiser (v1.1)

Things to try, each with the expected result. Tip: **Settings → Load sample data** gives you eight weeks of example spending (including a coffee-heavy current week), so History has something to show straight away.

| # | Try this | You should see |
|---|----------|----------------|
| 1 | Open the app with no data. | Add page. The bottom bar shows Add, Budget, History, Settings (no Timetable). History says “No spending recorded yet”. No errors. |
| 2 | On Add, leave the title empty and press **Add**. | “Please type what you need to add.” under the box, and the cursor jumps to it. Nothing is saved. |
| 3 | Money out, amount `-5`, `0`, `abc`, `12.345`, `2000000`. | Each gives a clear error (negative / more than £0 / numbers only / two decimal places / over £1,000,000). |
| 4 | Add a Money out, e.g. “Latte”, £4.10, Coffee. | “Added “Latte”… Go to Budget → · See this week’s spending →”. The second link opens History with the new total. |
| 5 | Set starting balances (Settings), add Money in to HSBC, Money out from HSBC, and a Transfer HSBC → Monzo. | Account cards add up. The transfer shows under “Transfers in/out” and is **not** counted in spending, the category chart or History. |
| 6 | Transfer with From = To. | The other drop-down flips automatically; if forced, error “From and To must be different accounts”. |
| 7 | Set a monthly budget and savings goal; add an Upcoming expense, then **More → Mark as paid**. | Progress bars fill; it turns into a Money out dated today and appears in this week’s History. |
| 8 | **History**, Week view, with sample data. | “Spent this week so far”, compared with the same point last week (e.g. Mon–Wed vs last Mon–Wed), plus “Your usual week”. |
| 9 | Spend noticeably more than usual in one category this week. | A **Higher than usual** card naming the category, how much, and your usual amount. That category is marked “higher than usual” in the list. |
| 10 | Tap a category under **By category**. | It opens to list each payment (name, day, account, amount). |
| 11 | Press ‹ and ›. | Moves back a week / forward again. › is greyed out on the current week; ‹ stops at your first week of spending. |
| 12 | Switch to **Month**. | Same layout per calendar month (“This month”, “Last month”, “October 2026”…). |
| 13 | In the chart, choose **Coffee** instead of All spending. Tap an older bar. | Bars show only coffee per week. Tapping a bar jumps to that week. |
| 14 | **Export to Excel**, open it. | Three sheets (Budget transactions, Upcoming expenses, Settings), dates as DD/MM/YYYY, £ amounts, drop-downs on Type, Account/From/To, Category. |
| 15 | In Excel add a good row and a bad row (Category “Nonsense”), save, **Import from Excel/CSV** (Add mode). | Good row added; existing rows skipped as duplicates; bad row listed with row number and reason. An old workbook with a Timetable sheet imports with a note that that sheet was skipped. |
| 16 | **Export backup**, **Clear all data**, **Import backup**. | Everything comes back. A random non-backup file is refused with a clear message. |
| 17 | Remove a category in Settings that some payments use, then close and reopen the app. | Those payments are still there with their old label (this used to drop them). |
| 18 | Phone checks: 375 px wide screen, dark mode, offline, midnight. | No sideways scrolling; dark/light follows the phone and the moon/sun button overrides it; after one online visit the hosted app opens in Airplane mode; if left open past midnight on a Sunday, History rolls over to the new week by itself. |

## Automated run (done before handing over)

A headless Chromium run at 375×812 and 1280×800, with the clock fixed to Wednesday 9 December 2026, checked: the new navigation and that the Timetable is gone; History’s empty state; with sample data, the week total (£42.85), the same-point comparison (▲ £7.65 vs £35.20), the usual week and the Coffee “Higher than usual” flag (£10.45 vs usual £5.23); expanding a category; ‹ / › limits; Month view; the per-category chart and tapping a bar; adding a payment and seeing History update; form errors; editing from Budget; Excel export (opened in openpyxl: three sheets) and importing an old workbook that still has a Timetable sheet; backup → clear → restore; loading old saved data that contains timetable items and a deleted category; no sideways scrolling at 375 px; no console errors.

What it can’t check: a real iPhone and real Microsoft Excel. Please try 14 and 18 on your own devices once.

The old `tests/` folder from v1.0 tests the Timetable, so it no longer applies. You can delete it.
