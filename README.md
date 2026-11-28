# Community Learning Center

[![Intro video preview: click to watch the full video with sound](video/preview.gif)](video/clc-intro.mp4)

A website for a community learning center. It manages learners, volunteer instructors, classes, attendance, progress notes and notices. It has no server: everything runs in the browser and data is saved in `localStorage`.

CSE326 project.

**Live site:** https://community-learning-center.netlify.app/

## Intro video

A 2-minute walkthrough of the HTML, CSS and JavaScript, with the site in action: [video/clc-intro.mp4](video/clc-intro.mp4) (subtitles: [video/clc-intro.srt](video/clc-intro.srt)).

## Team

| Member | Part |
|---|---|
| Iona | HTML: page structure, forms and validation |
| Devika | CSS: theme variables, responsive grid, role visibility, print styles |
| Amreesh | JavaScript: data, login and roles, class scheduling, attendance, reports |

## Pages

| File | What it does |
|---|---|
| `index.html` | Home: sign in, sign up, quick demo logins, dashboard and learner profile |
| `manage.html` | Learners, Classes & Instructors, Attendance, Progress Notes and My Learning Records tabs |
| `reports.html` | Reports with charts, plus Notices (announcements) |
| `style.css` | All styling, shared by the three pages |
| `script.js` | All the logic, shared by the three pages |

## Features

- **Three roles**:
  - The admin manages learners, instructors and classes.
  - An instructor marks attendance and writes progress notes.
  - A learner sees their own timetable, attendance and feedback.
- **One page, different views.** A `data-role` attribute on `<body>` plus CSS selectors hide the sections a role should not see.
- **Form validation** uses HTML attributes (`required`, `type="email"`, and a 10-digit phone `pattern`). The JavaScript also blocks duplicate emails.
- **Class scheduling**:
  - It checks for schedule clashes.
  - Enrollment cannot exceed a class's capacity.
- **Attendance percentages** are calculated live.
- **Safe output.** All user text is escaped before it is shown, which blocks script injection.
- **Responsive layout.** Grids collapse to one column below 860 px.
- **Print stylesheet** for clean printed reports.

## Run it

No build step and no dependencies. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Demo accounts

All demo accounts use the password `123`. The Home page also has one-click demo login buttons.

| Role | Email |
|---|---|
| Admin | iona@lpu.in |
| Instructor | amreesh@lpu.in |
| Learner | devika@lpu.in |

To restore the demo data, click **Reset Demo Data** in the footer of any page.
