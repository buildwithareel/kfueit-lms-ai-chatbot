# KFUEIT LMS Demo with AI Chatbot Assistant

A demo university LMS portal with an **AI chatbot** that answers student questions about attendance, timetable, pending tasks, teachers and fee challans. The chatbot is an **n8n AI Agent** (Google Gemini) that reads live data from a **Google Sheet**.

Built as an AI lab project: *AI customer-support chatbot proposal for a business, with sample dialogues and a working demo.*

> **Disclaimer:** This is a student project with dummy data. It is not affiliated with or endorsed by KFUEIT. No real student records are used or accessed.



## Features
- Login page, dashboard with active course cards, attendance, timetable, challans, and other portal pages
- Clickable **Tasks** buttons with live countdowns for pending tasks
- Light and dark theme with a clean glass style
- Floating chatbot with animated chat window, typing indicator and suggestion chips
- AI Agent that understands English, Roman Urdu and Urdu
- All bot answers come from Google Sheets through n8n, with no data hard-coded for the bot
- Chat memory per session, so follow-up questions work

## How it works
```mermaid
flowchart LR
  A[Student in LMS portal] --> B[Chat widget]
  B -->|POST JSON| C[n8n Webhook]
  C --> D[AI Agent - Gemini]
  D <--> M[Chat memory]
  D <-->|tool calls| S[(Google Sheet)]
  D --> R[Respond to Webhook]
  R -->|reply JSON| B
```

1. The student types a question in the chat widget.
2. `index.html` sends `{ message, session_id, student: { name, reg_no } }` to the n8n webhook.
3. The AI Agent decides which Google Sheet tool to call (Courses, Tasks, Timetable, Challans, FAQ, Student_Info), reads the rows, and writes a short answer.
4. n8n returns `{ "reply": "..." }` and the widget shows it.

More detail: [docs/architecture.md](docs/architecture.md)

## Tech stack
| Part | Tool |
|---|---|
| Frontend | Single-file HTML, CSS and JavaScript (built with vibe coding) |
| Automation / backend | n8n (AI Agent, Webhook, Window Buffer Memory) |
| LLM | Google Gemini |
| Database | Google Sheets (6 tabs) |
| Hosting | GitHub Pages / Netlify |

## Repository structure
```
kfueit-lms-ai-chatbot/
├── index.html                    # the LMS portal + chat widget
├── n8n/
│   └── lms-chatbot-workflow.json # import this into n8n
├── data/
│   ├── LMS_Demo_Data.xlsx        # import into Google Sheets
│   └── csv/                      # same data as CSV files
├── docs/
│   ├── architecture.md
│   ├── setup-guide.md
│   └── sample-dialogues.md
├── LICENSE
└── README.md
```

## Quick start
Full steps are in [docs/setup-guide.md](docs/setup-guide.md). In short:

1. **Google Sheet:** upload `data/LMS_Demo_Data.xlsx` to Google Sheets (File, Import).
2. **n8n:** import `n8n/lms-chatbot-workflow.json`, add your Gemini and Google Sheets credentials, point the 6 sheet tools to your sheet, then set the workflow to Active.
3. **Portal:** copy the n8n **Production URL** into `N8N_WEBHOOK_URL` near the top of the script in `index.html`.
4. Open `index.html` in a browser, log in with any name, registration number and password, and click the chat button.

## Sample questions
- What is my attendance in Functional English?
- Which subject has my lowest attendance?
- What classes do I have tomorrow?
- What are my pending tasks in AI Lab?
- Do I have a pending challan?
- How do I get my roll no slip?
- Meri ICT ki attendance kitni hai?

More in [docs/sample-dialogues.md](docs/sample-dialogues.md).

## Limitations and future work
- Read-only: the bot cannot generate challans or change data
- The portal pages use static demo data, while the bot reads from Google Sheets, so the two must be kept in sync
- Voice input and replies (speech-to-text and text-to-speech) are planned
- A real login with per-student data, and WhatsApp integration, are possible next steps

## Screenshots : 

[Workflow](AI_chatbot_workflow.png)

[Chatbot working](chatbot_working.png)

[lms porta](lms_portal_homepage)



## Security note
Do not commit your real n8n webhook URL to a public repository. Anyone who has it can use your workflow and your AI quota. Paste it only into your own deployed copy.

## Author
Areel Arshad, BS Artificial Intelligence student.

## License
MIT, see [LICENSE](LICENSE).
