# Architecture

## Components
| Component | Role |
|---|---|
| Portal (`index.html`) | Login, dashboard, attendance, timetable and other pages, plus the chat widget |
| n8n Webhook | Receives chat messages (POST `/webhook/lms-chatbot`) |
| AI Agent | Gemini model with a system prompt, chat memory and 6 Google Sheet tools |
| Google Sheet | The data: Student_Info, Courses, Tasks, Timetable, Challans, FAQ |
| Respond to Webhook | Sends `{ "reply": "..." }` back to the widget |

## Request and response
```json
// request (POST, JSON)
{ "message": "What is my attendance in ICT?", "session_id": "s8k2x9ab", "student": { "name": "Ali Raza", "reg_no": "dsai261103099" } }

// response
{ "reply": "Your attendance in Introduction to ICT is 100 percent. Great work!" }
```

## Google Sheet tabs
| Tab | Columns |
|---|---|
| Student_Info | reg_no, student_name, program, section, semester, session_start |
| Courses | course_code, course_name, teacher, section, course_type, credit_hours, attendance_percent, attendance_status, sessional_marks, pending_tasks |
| Tasks | task_id, course_code, course_name, teacher, task_title, due_datetime, status |
| Timetable | slot_id, day, day_order, start_time, end_time, course_code, course_name, teacher, room, class_type |
| Challans | challan_no, description, amount_pkr, due_date, status |
| FAQ | category, question, answer |

Each tab is a flat table with one header row, no merged cells and no empty rows, so n8n returns clean rows.

## Design decisions
- **Whole-tab reads:** the tables are small, so each tool returns all rows and the agent picks what it needs. This avoids empty-filter problems.
- **Date awareness:** the system prompt includes the current Pakistan time, so "today", "tomorrow" and "time left" work.
- **Plain-text replies:** the widget shows text only, so the agent is told not to use markdown.
- **Read-only agent:** it can answer and explain portal steps, but it has no tools that change data.
