# Test results

Each question was run twice: once as hand-written SQL in the database's SQL editor, and once as a plain-English question to the n8n agent. The numbers were then compared.

## Question 1: Tracks that have never been sold (top 5 longest)

**SQL editor**

![SQL query](test-results/q1_never_sold_sql.png)

**SQL result**

![SQL result](test-results/q1_never_sold_sql_result.png)

**n8n agent**: the prompt also asked it to convert milliseconds into minutes.

![n8n answer](test-results/q1_never_sold_n8n.png)

**Result:** match.

---

## Question 2: Country with the highest spend on Rock

**SQL editor**

![SQL query](test-results/q2_rock_country_sql.png)

**SQL result**

![SQL result](test-results/q2_rock_country_sql_result.png)

**n8n agent**

![n8n answer](test-results/q2_rock_country_n8n.png)

**Follow-up questions (chat memory)**

![Follow-up](test-results/q2_follow_up_memory.png)

**Result:** match, and follow-ups worked.

---

## Question 3: Average tracks per invoice and average order value (USA)

**SQL editor**

![SQL part 1](test-results/q3_avg_tracks_sql_part1.png)
![SQL part 2](test-results/q3_usa_aov_sql_part2.png)
![SQL part 3](test-results/q3_usa_aov_sql_part3.png)

**SQL result**

![Average tracks, all invoices](test-results/q3_avg_tracks_sql_result.png)
![USA tracks and AOV](test-results/q3_usa_aov_sql_result.png)

**n8n agent**

![n8n answer](test-results/q3_n8n_answer.png)

**Business insight follow-up**

![Insight 1](test-results/q3_n8n_insight_1.png)
![Insight 2](test-results/q3_n8n_insight_2.png)

**Result:** match for the USA (5.43 tracks, 5.75 AOV).

---

## Question 4: Top 5 artists by revenue

**SQL editor**

![SQL query](test-results/q4_top_artists_sql.png)

**SQL result**

![SQL result](test-results/q4_top_artists_sql_result.png)

**n8n agent**

![n8n answer](test-results/q4_top_artists_n8n.png)

**Result:** match.
