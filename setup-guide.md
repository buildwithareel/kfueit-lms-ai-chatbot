# Setup guide

## 1. Google Sheet
1. Go to sheets.google.com and create a blank sheet.
2. File, Import, Upload, choose `data/LMS_Demo_Data.xlsx`.
3. Select "Replace spreadsheet" and keep "Convert text to numbers, dates and formulas" ticked, then Import.
4. Keep the tab names exactly: Student_Info, Courses, Tasks, Timetable, Challans, FAQ.

## 2. n8n workflow
1. In n8n choose Import from File and select `n8n/lms-chatbot-workflow.json`.
2. **Gemini Chat Model:** add a Google Gemini (PaLM) API credential (key from Google AI Studio). Change the model if `gemini-2.5-flash` is not available.
3. **Six Google Sheets tool nodes** (Courses_Sheet, Tasks_Sheet, Timetable_Sheet, Challans_Sheet, FAQ_Sheet, Student_Info_Sheet): choose your Google Sheets OAuth credential, then pick your sheet file and the tab with the same name.
4. Save and set the workflow to **Active**.
5. Open the Webhook node and copy the **Production URL** (contains `/webhook/`, not `/webhook-test/`).

## 3. Connect the portal
In `index.html` find this line near the top of the script and paste your URL:
```js
const N8N_WEBHOOK_URL = "https://YOUR-N8N-DOMAIN/webhook/lms-chatbot";
```
Open `index.html`, log in with any details, and test the chat.

## 4. Test the webhook alone
```
curl -X POST "YOUR_WEBHOOK_URL" -H "Content-Type: application/json" \
  -d '{"message":"What is my attendance in ICT?","session_id":"t1","student":{"name":"Ali","reg_no":"dsai261103000"}}'
```
Expected: `{"reply":"..."}`

## 5. Deploy with GitHub Pages
1. Push this repository to GitHub.
2. Settings, Pages, Source: Deploy from a branch, branch `main`, folder `/ (root)`.
3. Your site is at `https://YOUR-USERNAME.github.io/kfueit-lms-ai-chatbot/`.

## Troubleshooting
| Problem | Fix |
|---|---|
| "Could not reach the server" in chat | Workflow must be Active; use the Production URL; check the browser Console (F12) |
| CORS error | Keep "Allowed Origins" set to `*` in the Webhook node |
| Bot says it has no data | Re-select the sheet and tab in each Google Sheets tool node |
| Times look like 9:00:00 | Harmless, the agent shows them as HH:MM |
