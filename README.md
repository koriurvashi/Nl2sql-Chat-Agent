# 💬 NL2SQL Chat Agent

**Ask a database questions in plain English and get answers backed by real SQL results.**
A no-code AI agent built in n8n with Llama 3.3 70B (Groq) and PostgreSQL (Supabase).

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Llama%203.3%2070B-F55036)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-336791?logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-NL2SQL-4479A1)

![Workflow canvas](docs/images/workflow-canvas.png)

---

## 🎯 The problem

Business users have questions about their data, but writing SQL is a barrier. They wait for an analyst, or they guess.
This agent lets anyone type a question like *"Which 5 artists have generated the most total revenue?"* and get a clear answer with the actual numbers, in seconds.

## ⚙️ How it works

```mermaid
flowchart LR
    A[Chat message] --> B[AI Agent<br/>Llama 3.3 70B on Groq]
    B -->|writes PostgreSQL| C[Postgres tool<br/>Supabase]
    C -->|query results| B
    M[(Chat memory<br/>last 3 messages)] <--> B
    B --> D[Answer with numbers and insight]
```

1. The user sends a question in the n8n chat.
2. The agent turns it into a PostgreSQL query, using the schema and join rules written in its prompt.
3. The Postgres tool runs the query on the database.
4. The agent reads the result and replies with the real numbers plus a short insight.
5. Chat memory keeps the last 3 messages, so follow-ups like *"and the second highest?"* work.

## ✨ Features

- **Plain-English to SQL** with multi-table JOINs and CTEs.
- **Schema-aware prompt**: tables, columns and join paths are listed, so the model does not invent names.
- **Read-only behaviour**: it refuses DELETE, DROP and UPDATE requests.
- **No placeholders**: the prompt requires actual results, never "XXX" or a description of the query.
- **Insight, not just numbers**: answers explain what the figure means in context.
- **Conversation memory** for follow-up questions.
- **Resilience**: retry on failure (2 tries, 5 seconds apart) and a cap of 10 agent iterations.

## 🧰 Tech stack

| Layer | Tool |
|---|---|
| Orchestration | n8n (Chat Trigger, AI Agent, Postgres tool, Postgres chat memory) |
| LLM | Llama 3.3 70B Versatile via Groq |
| Database | PostgreSQL on Supabase |
| Dataset | [Chinook](https://github.com/lerocha/chinook-database) (a digital music store: artists, albums, tracks, customers, invoices) |

## ✅ Testing

I checked the agent against hand-written SQL on four business questions. For each one I ran my own query in the SQL editor, then asked the agent the same question in plain English and compared the numbers.

| # | Question | SQL result | Agent answer | Match |
|---|---|---|---|---|
| 1 | Which tracks have never been sold? Top 5 longest | The Man With Nine Lives (49 min) leads the list | Same 5 tracks, with exact minutes | ✅ |
| 2 | In which country do customers spend the most on Rock? | USA, 155.43 | USA, $155.43 | ✅ |
| 3 | Average tracks per invoice, and average order value for the USA? | 5.43 tracks, 5.75 AOV | 5.43 tracks, $5.75 | ✅ |
| 4 | Which 5 artists generated the most revenue? | Iron Maiden 138.60, U2 105.93, Metallica 90.09, Led Zeppelin 86.13, Lost 81.59 | Same 5 artists, same values | ✅ |

**4 of 4 answers matched the SQL output.** Two details are worth knowing:
- In question 1 I added "change the milliseconds into minutes" to the prompt to get the unit I wanted, and the answer then matched.
- Follow-up questions such as *"what about the most popular genre in Germany?"* and *"and the second highest?"* worked through chat memory.

Four questions is a small test set. See [`docs/test-results.md`](docs/test-results.md) for every screenshot.

### Example conversation

> **You:** Which 5 artists have generated the most total revenue?
> **Agent:** The top 5 artists by total revenue are Iron Maiden with $138.60, U2 with $105.93, Metallica with $90.09, Led Zeppelin with $86.13, and Lost with $81.59.

> **You:** What about the most popular genre in Germany?
> **Agent:** The most popular genre in Germany is 'Rock', with a total expenditure of $61.38.
> **You:** And second highest?
> **Agent:** The second most popular genre in Germany is 'Metal', with a total expenditure of $24.75.

## 🚀 Set it up

1. **Database:** create a Supabase project and load the [Chinook PostgreSQL dataset](https://github.com/lerocha/chinook-database).
2. **n8n:** import [`workflow/nl2sql-chat-agent.json`](workflow/nl2sql-chat-agent.json) (Workflows → Import from file).
3. **Credentials:** open each node that shows a warning and add your own:
   - **Groq** API key (Groq Chat Model node)
   - **Postgres** connection from Supabase (Postgres tool and Postgres Chat Memory nodes)
4. Open the chat and ask a question.

No keys or passwords are stored in this repository. The exported workflow contains no credentials, so you connect your own.

## 🧠 Design decisions

- **Schema in the prompt.** Listing every table, column and join path stops the model guessing names. The prompt is in [`prompts/system-prompt.md`](prompts/system-prompt.md).
- **Quoting rule for PostgreSQL.** Chinook uses mixed-case names, which PostgreSQL needs in double quotes. The prompt states this rule, which removed a common source of errors.
- **Table-prefixed columns.** Several tables share a `Name` column, so the prompt asks for `artist."Name"` style references to avoid ambiguity errors.
- **Revenue is defined once.** Revenue is `UnitPrice * Quantity` from `invoiceline`, so every answer uses the same definition.
- **Short memory.** A window of 3 messages keeps follow-ups working while limiting token use.

## ⚠️ Limitations

- **The read-only rule is enforced by the prompt, not the database.** For real use, connect with a read-only database role so a bad query cannot change data.
- The schema is written into the prompt, so a different database needs an updated prompt.
- Tested on 4 questions. A larger benchmark would give a better accuracy figure.
- Memory covers only the last 3 messages.

## 🔭 Next steps

- Build a larger test set (20+ questions) and report accuracy.
- Add a read-only database user.
- Read the schema automatically instead of hardcoding it.
- Add chart output for questions about trends.

## 📁 Repository structure

```
nl2sql-chat-agent/
├── README.md
├── workflow/
│   └── nl2sql-chat-agent.json   # importable n8n workflow (no credentials)
├── prompts/
│   └── system-prompt.md         # agent instructions
└── docs/
    ├── test-results.md          # question-by-question evidence
    ├── test-results/            # screenshots
    └── images/                  # workflow canvas
```

---

**Urvashi Kori** · Data / Research Analyst
🔗 [LinkedIn](https://linkedin.com/in/urvashi07)
