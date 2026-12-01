# School Model Training Dashboard in Power BI

This README explains what I built and how I handled each problem on the way.

It is a six-page Power BI dashboard that mirrors part of the requirements of the School Model project: 2,271 training courses in 2,271 schools across 16 education directorates, three training days per course, about 25 trainees a day, over seven months.

**The data is synthetic.** I generated it myself to match the project's structure, so the numbers look realistic but they are not real. There are no real schools, trainers or trainees in it.

## The brief, and where I started

The job was a tracking dashboard for a large programme running over hundreds of operating days in thousands of schools. I did not start with charts. I started with who opens the dashboard and what they need to know, and ended up with five questions. Each one became a page:

| Question | Page |
| --- | --- |

This README explains what I built and how I handled each problem on the way.

It is a six-page Power BI dashboard that mirrors part of the requirements of the School Model project: 2,271 training courses in 2,271 schools across 16 education directorates, three training days per course, about 25 trainees a day, and a seven-month contract.

**The data is synthetic.** I generated it myself to match the project's structure, so the numbers look realistic but they are not real. There are no real schools, trainers or trainees in it. The data itself covers the period from December 2024 up to about today.

This README explains what I built and how I handled each problem on the way.

It is a six-page Power BI dashboard that mirrors part of the requirements of the School Model project: 2,271 training courses in 2,271 schools across 16 education directorates, three training days per course, and about 25 trainees a day.

**The data is synthetic.** I generated it myself to match the project's structure, so the numbers look realistic but they are not real. There are no real schools, trainers or trainees in it.

## The brief, and where I started

The job was a tracking dashboard for a large programme running over hundreds of operating days in thousands of schools. I did not start with charts. I started with who opens the dashboard and what they need to know, and ended up with five questions. Each one became a page:

| Question | Page |
| --- | --- |
| How is the programme doing overall? | Overview (نظرة عامة) |
| Are trainees showing up? | Attendance (الحضور) |
| Is each school ready before the visit? | Readiness (الجاهزية) |
| What happens in the field every day? | Operations (التشغيل) |
| Is the evidence and the output complete? | Quality and Outputs (الجودة, المخرجات) |

Every page leads with the numbers a decision maker needs, with the detail underneath.

## The data: problem and fix

**Problem:** there is no real data to work on, and a dashboard built on random numbers says nothing.

**Fix:** I built a workbook with 11 tables that follow the project's structure:

| Table | What is in it |
| --- | --- |
| الإدارات | 16 education directorates |
| المدربون | 300 trainers |
| الدورات | 2,271 courses |
| المتدربون | 30,000 trainees |
| التسجيلات | about 150,000 registrations |
| الحضور | attendance of each trainee in each session, about 464,000 rows |
| التكاليف | the cost of each course |
| التشغيل | one row per school per operating day |
| الجودة | evidence completion, notes and corrective actions per school |
| المخرجات | photos, shields and final report status per school |
| المدارس (الجاهزية) | one row per school: region, directorate, course, hall, internet, catering and hall booking status |

I also built a chain into the data on purpose: schools whose course had lower attendance are more likely to have readiness gaps, and those gaps come back later as operational challenges, lower evidence completion and slower outputs. That way the pages connect and there is something to read.

**Problem:** real data is never clean, so I kept the usual mistakes in the workbook: duplicate rows, dates in different formats, blank cells, the same directorate written in different ways, and costs mixed with "ريال" and commas.

**Fix:** all of it was cleaned in Power Query before loading, so everything after that works on stable data.

## The model

![The data model](Screenshots/00-data-model.jpg)

Five dimensions (الإدارات، المدربون، الدورات، المتدربون، المدارس (الجاهزية)) and six fact tables (التسجيلات، الحضور، التكاليف، التشغيل، الجودة، المخرجات), all joined to the Date table. All measures sit in one separate table, grouped in display folders by table name, so anyone opening the file can find a measure fast.

## Key measures

There are about 46 measures, and many of them are the same pattern on a different status. These are the ones where the calculation choice needs explaining:

| Measure | Calculation | Why |
| --- | --- | --- |
| Attendance Rate | present rows / all attendance rows | absence and excused use the same denominator, so the three add up to 100% |
| Completion Rate | completed registrations / all registrations | withdrawal rate works the same way |
| Total Trainees | `DISTINCTCOUNT` on trainee code | a trainee in three courses counts once |
| Hall Ready Rate | `DIVIDE(CALCULATE([Schools], hall status = "ready"), [Schools])` | same pattern for the other readiness rates; the denominator is always the schools in the current filter |
| Avg Active Schools per Day | active school days / operating days | operating days count distinct dates, not rows |
| Open Escalations | operation rows with escalation status "open" | |
| Avg Evidence Completion | average of evidence completion % | |
| On-Time Rate | quality rows marked on time / all quality rows | |
| Quality Schools, Outputs Schools | `DISTINCTCOUNT` on school code | so the cards match the school count, not the row count |

The rest (photos, shields and report rates, cost, course counts and so on) follow the same approach.

## The six pages

1. **نظرة عامة** — six cards (total courses, courses started, total trainees, completion rate, attendance rate, total cost), courses by month, by field and by type. Slicers: year, directorate, field, course type.
2. **الحضور** — registrations and the attendance, absence, excused and withdrawal rates, then attendance by month, course type and directorate.
3. **الجاهزية** — school count and the hall, internet, catering and hall booking rates, and unready schools by region. Slicers: region, hall status, visit month.
4. **التشغيل** — active school days, operating days, the daily average and open escalations, plus the top 10 coordinators.
5. **الجودة** — evidence completion, on-time rate and open corrective actions, and the lowest 10 schools on evidence completion.
6. **المخرجات** — photos uploaded, shields delivered and final report ready rates, compared by region.

![Readiness](Screenshots/04-readiness.jpg)

![Attendance](Screenshots/05-attendance.jpg)

![Operations](Screenshots/03-operations.jpg)

![Quality](Screenshots/02-quality.jpg)

![Outputs](Screenshots/01-outputs.jpg)

## Problems I hit and how I fixed them

- **The directorate and course slicers did not filter the school pages.** The courses table and the schools table were connected but the filter only travelled one way. I set the cross-filter direction on that relationship to Both, then checked that the main numbers (2,271 schools, 88.90%, 5,496) did not move.
- **Some cards did not respond to slicers.** Their measures counted rows in the wrong table. I rebuilt the trainee count on distinct trainee codes and the attendance rate on the attendance table.
- **Months sorted alphabetically.** The month column came in as text, so I changed it to a date.
- **A card showed a blank where it should have shown zero.** Fixed so it does not look like a fault.
- **Duplicate rows and mixed date formats in the source.** Cleaned in Power Query before loading.

The rule I followed: every time I change something in the model, I go back and check the main numbers did not move.

## What the data shows

- 2,271 schools. Hall readiness 88.90%, internet 90.93%, catering confirmed 92.51%, hall booking complete 91.46%.
- 5,496 active school days over 701 operating days, about 8 schools active on a normal day.
- 150,000 registrations: attendance 79.86%, absence 13.10%, excused 7.03%, withdrawal 13.27%.
- Quality: average evidence completion 89%, on-time 83%, and 621 open corrective actions.
- Outputs: photos uploaded 87%, shields delivered 73%, final report ready 83%.
- 439 open escalations out of 5,496 operation records.

## Files

- `School Model Training Dashboard.pbix` — the Power BI file, with the data loaded inside it.
- `Screenshots/` — the model and the pages.

---

Hassan Elhaw
