# School Model Training Dashboard in Power BI

A six-page Power BI dashboard for a training programme shaped like the School Model project: 2,271 training courses in 2,271 schools across 16 education directorates, three training days per course, about 25 trainees a day, over seven months.

I built it to mirror part of the requirements of that project, so the pages, the measures and the filters follow what the work needs day to day: attendance and absence, readiness before the visit, daily operations, quality of the evidence, and the outputs each school has to deliver.

**The data is synthetic.** I generated it myself to match the project's structure, so the numbers look realistic but they are not real. There are no real schools, trainers or trainees in it.

## The data

The workbook has 11 tables:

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

I also added a Date table and a separate measures table.

The workbook keeps the mistakes I wanted to practise on in Power Query: duplicate rows, dates written in different formats, blank cells, the same directorate name written in different ways, and cost numbers mixed with "ريال" and commas. All of it was cleaned in Power Query before loading.

The data also has a chain built into it on purpose, so the dashboard shows something worth reading: schools whose course had lower attendance are more likely to have readiness gaps, and those gaps come back later as operational challenges, lower evidence completion and slower outputs.

## The model

![The data model](Screenshots/00-data-model.jpg)

Five dimensions (الإدارات، المدربون، الدورات، المتدربون، المدارس (الجاهزية)) and six fact tables (التسجيلات، الحضور، التكاليف، التشغيل، الجودة، المخرجات), all joined to the Date table. The courses-to-schools relationship is the one I set to filter in both directions so the directorate and course slicers reach the school pages.

## The six pages

1. **نظرة عامة** — six cards (total courses, courses started, total trainees, completion rate, attendance rate, total cost), courses by month, by field and by type. Slicers: year, directorate, field, course type.
2. **الحضور** — cards for registrations, attendance, absence, excused and withdrawal rates, then attendance by month, by course type and by directorate, with trainer, field, type, year and directorate slicers.
3. **الجاهزية** — school count and hall readiness, internet, catering and hall booking rates, schools by visit month, unready schools by region, and a readiness table by region. Slicers: region, hall status, visit month.
4. **التشغيل** — active school days, operating days, average active schools a day, trainees attended and open escalations, plus active days by region and by month, the top 10 coordinators, and escalations by status and by region.
5. **الجودة** — quality schools, average evidence completion, on-time rate and open corrective actions, with evidence completion by region, the lowest 10 schools, on-time share by region and the corrective action donut.
6. **المخرجات** — outputs schools, photos uploaded, reports ready and shields delivered, the status of each one, and the three output rates compared by region.

![Readiness](Screenshots/04-readiness.jpg)

![Attendance](Screenshots/05-attendance.jpg)

![Operations](Screenshots/03-operations.jpg)

![Quality](Screenshots/02-quality.jpg)

![Outputs](Screenshots/01-outputs.jpg)

## How I calculated things

- **Attendance Rate** is present rows divided by all attendance rows. Absence and excused rates use the same denominator, so the three add up to 100%.
- **Completion Rate** is completed registrations divided by all registrations; **Withdrawal Rate** is the same idea for withdrawn ones.
- **Total Trainees** counts distinct trainee codes in the registrations table, not rows, so a trainee in three courses is counted once.
- **Readiness rates** are all built the same way: `DIVIDE(CALCULATE([Schools], 'المدارس (الجاهزية)'[status] = "..."), [Schools])`, so the denominator is always the number of schools in the current filter.
- **Active School Days** counts operations rows where the school is marked active. **Operating Days** counts distinct dates in the operations table, and the daily average divides one by the other.
- **Quality Schools** and **Outputs Schools** count distinct school codes in those tables, so the cards match the school count instead of the number of rows.
- All measures sit in one measures table, grouped in display folders by table name.

## What the data shows

- 2,271 schools. Hall readiness 88.90%, internet 90.93%, catering confirmed 92.51%, hall booking complete 91.46%.
- 5,496 active school days over 701 operating days, about 8 schools active on a normal day.
- 150,000 registrations: attendance 79.86%, absence 13.10%, excused 7.03%, withdrawal 13.27%.
- 370,508 trainee attendances recorded in the operations log.
- Quality: average evidence completion 89%, on-time 83%, and 621 open corrective actions.
- Outputs: photos uploaded 87%, shields delivered 73%, final report ready 83%.
- 439 open escalations out of 5,496 operation records.

## Mistakes I fixed on the way

- The directorate and course slicers did not filter the school pages. The courses table and the schools table were connected but the filter only travelled one way. I set the cross-filter direction on that relationship to Both, then checked that the main numbers (2,271 schools, 88.90%, 5,496) did not move.
- Some cards did not respond to slicers because their measures counted rows in the wrong table. I rebuilt the trainee count on distinct trainee codes and the attendance rate on the attendance table.
- The month column came in as text, so it sorted alphabetically instead of by month. I changed it to a date.
- A card showed a blank where it should have shown zero.
- Duplicate rows and mixed date formats in the source, fixed in Power Query before loading.

## Files

- `School Model Training Dashboard.pbix` — the Power BI file, with the data loaded inside it.
- `Screenshots/` — the model and the pages.
