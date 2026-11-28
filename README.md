# Fairly

**Peer ratings, done fairly.**

Fairly is a peer feedback platform built for **42 Amman**. Students recognize helpful teammates, raise concerns with context, and follow their own rating over time. Staff get a separate workspace to manage voting, understand participation, and review suspicious activity.

New to 42? It is a peer-learning programming network where collaboration and peer evaluation are part of everyday learning. Fairly gives that community a structured way to give feedback about how people work together.

[See the screens](#a-walk-through-fairly) · [What makes it useful](#what-makes-it-useful) · [Run locally](#run-locally) · [Technical details](#technical-details)

![Fairly student dashboard with a private rating, voting deadline, remaining votes, and rating history](docs/screenshots/student-dashboard.png)

*Actual application screenshots from a local demo. Scores, voting history, and activity are sample data; they do not represent real student evaluations. The username-only sign-in shown below is the explicit local demo mode.*

## A walk through Fairly

### A shared starting point

**Students and staff share one login page.** Everyone enters their Intra username in the same form. The backend looks up that account in the database and uses its saved role to decide which experience to open—there is no separate staff login or role selector.

| Account found in the database | After a successful sign-in |
| --- | --- |
| Staff | Opens the staff dashboard at `/staff/`, with access to participation, student records, abuse review, and configuration. |
| Student, first visit | Opens onboarding to introduce the rules and choose an accent color, then continues to the student dashboard. |
| Student, returning visit | Opens the student dashboard, showing their own rating, history, and available votes. |

The project uses the **42 API to collect campus profile information and Intra usernames**. Eligible student profiles are imported into the local database. Staff Intra usernames are maintained in a [trusted roster](backend/staff-roster.json) and provisioned into that same database as staff accounts. The database therefore already knows which usernames belong to staff before anyone signs in; users cannot choose or grant themselves that role.

Normal sign-in requires a password after campus-email setup. If manual student approval is enabled, a newly verified student sees a waiting screen until staff approve access. The screenshots show the **local demo mode**, where an existing eligible username is enough to demonstrate the same role-based routing without email or password steps. The roster is stored locally, so signing in does not make another request to the 42 API.

![Fairly sign-in screen with cyan branding, privacy promises, and the local demo username form](docs/screenshots/sign-in.png)

### Explain the rules before the first vote

Onboarding introduces the student, explains privacy and the three-star scale, then lets them choose an accent color. Students learn what happens to their feedback before they start using the app.

![Onboarding explaining anonymous votes, the three-star scale, serious-vote explanations, and voting windows](docs/screenshots/onboarding.png)

### Keep the student dashboard focused

The dashboard brings together the student's **own average**, cumulative rating history across closed voting windows, the current deadline, remaining votes, and the ratings they have submitted. Students can choose a peer without seeing anyone else's score or received feedback.

The large dashboard preview at the top of this README shows this screen. The open window has no final history value until it closes.

### Give feedback with context

A vote uses a simple scale:

| Stars | Meaning | Submission |
| --- | --- | --- |
| 3 | Positive | Recognize a helpful interaction; labels are optional. |
| 2 | Mixed | Describe a mixed experience using the available labels. |
| 1 | Serious issue | Choose a permitted flag and provide an explanation for staff. |

Staff control the labels available at each star level. The server checks the voting window, eligibility, roster membership, remaining allowance, and duplicate submissions before accepting a vote.

![Rating a peer with three stars and a Community contributor label in a side panel](docs/screenshots/rating-submission.png)

### Give staff the bigger picture

The staff workspace turns individual votes into a manageable view of the community:

- **Overview:** submissions, participation, students still to participate, activity, and open abuse cases.
- **Students:** searchable records, window participation, given and received ratings, and rating averages.
- **Ratings:** browse by recipient, stars, or label; inspect the underlying records and export matching results.
- **Abuse review:** read findings and evidence, identify the students involved, and resolve cases with a reason and selected exclusions.
- **Configuration:** manage voting windows, participation targets, vote limits, and label availability.
- **Accounts and activity:** approve students, inspect the trusted staff roster, and follow recorded staff actions.

![Staff overview with participation metrics, voting-window controls, rating activity, and navigation to review and configuration](docs/screenshots/staff-overview.png)

## What makes it useful

**Privacy with staff accountability.** Students see their own average and their own submitted votes. They cannot see who rated them, received labels, or another student's score. Staff can inspect identities and explanations when reviewing a case. Feedback is anonymous between students, rather than anonymous to staff.

**A deliberate voting process.** Voting happens within staff-controlled windows. Each window captures its participant roster and sets a maximum allowance and minimum participation target. The minimum is a target, not a prerequisite for submitting a vote. A serious rating needs a flag and explanation.

**Human decisions supported by evidence.** Detectors flag patterns such as concentrated voting, repeated ratings across windows, reciprocal low ratings, persistent boosting groups, bursts, and extreme voting. Serious reports and refused attempts also provide review context. Findings are review signals, not proof that an accusation is true. Staff decide which linked votes to exclude and record why.

**Consistent results across both apps.** Accepted votes count immediately. Staff exclusions recalculate scores while preserving the original records and consumed voting allowance. Student and staff interfaces use the same Django database and session system.

**Careful handling of repeated actions.** Submission idempotency makes an identical retry return the accepted result instead of creating a second vote. Database constraints enforce one vote per voter–recipient pair per window. Version checks help prevent staff from overwriting stale configuration.

**An interface made for the task.** The student experience supports desktop and mobile, with a personal accent color, readable controls, and an installable app shell. The staff workspace emphasizes search, pagination, individual records, and focused review pages. Cyan, dark outlines, Space Grotesk, and JetBrains Mono tie the screens together.

## Run locally

Requires **Python 3.11+**, **Node.js 20.19+ or 22.12+**, and npm. From the repository root:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -r backend/requirements.lock
# First setup only: keep your .env if it already exists.
cp backend/.env.example backend/.env
python backend/manage.py migrate
python backend/manage.py provision_staff
npm --prefix frontend ci
npm --prefix frontend run build
npm --prefix staff-frontend ci
npm --prefix staff-frontend run build
python backend/manage.py runserver 127.0.0.1:8000
```

Open **[http://127.0.0.1:8000/login](http://127.0.0.1:8000/login)**. One Django server serves both apps. On later runs, only activate the environment and start the server; rebuild the frontend after changing its source.

**Try the demo:** on a fresh, disposable local database, set `DJANGO_DEBUG=true` and `LOCAL_DEMO_LOGIN=true` in `backend/.env`, run `python backend/manage.py seed_students`, then restart the server. Enter **`mhasan`** for a student or **`jsukkari`** for staff, without a password. The seed creates onboarded sample students and an open window, and sets known demo passwords on the named accounts. Use it only locally; screenshot scores and history are additional sample data.

For real profile imports, account setup, live reload, and environment configuration, see the [connected-app guide](INTEGRATION.md), [backend guide](backend/README.md), and [account guide](backend/ACCOUNTS.md).

## Technical details

| Layer | Implementation |
| --- | --- |
| Student app and shared login | React 18, TypeScript, React Router, Vite |
| Staff workspace | React, JavaScript, Vite |
| Backend | Django 5.2, session authentication, JSON API under `/api/v1` |
| Storage | SQLite for local debug; PostgreSQL for deployment |
| Profiles | Authorized 42 API import; protected photo delivery with local storage |
| Review and audit | Persisted findings, linked evidence, staff decisions, exclusions, and audit records |
| Installable shell | Web app manifest and service worker; API responses are not cached |

Both frontends call the backend by default. Real workspace records are not stored in browser localStorage, and backend errors do not silently switch to demo data. The student app has a separate, explicitly enabled development mock adapter.

### Detection and maintenance

The current implementation queues detection work for accepted votes and blocked attempts, and attempts to process it after the transaction commits. Whole-window scans provide a catch-up pass, including patterns that span voting windows:

```sh
.venv/bin/python backend/manage.py scan_abuse
.venv/bin/python backend/manage.py capture_window_rosters
```

Schedule roster capture and catch-up scans for a deployed installation. Detection thresholds live in [the detector implementation](backend/profiles/detection.py); they are heuristics that need campus feedback and calibration. Some older planning and integration documents still describe detection as pending; the current implementation and tests cover the running detectors.

### Verify changes

```sh
.venv/bin/python backend/manage.py check
.venv/bin/python backend/manage.py test profiles.tests --noinput
npm --prefix frontend run typecheck
npm --prefix frontend run build
npm --prefix staff-frontend test
npm --prefix staff-frontend run build
```

The backend suite covers account setup/recovery, role boundaries, profile import, private photos, student submissions, voting rules, detection, staff review, and PWA routes. Staff model tests cover calculations, filtering, grouping, review transitions, and CSV output.

### Deployment scope

The repository includes a [Render blueprint](render.yaml), a [build script](bin/render-build.sh), and [deployment notes](docs/deploy.md). Configure PostgreSQL, HTTPS, trusted hosts/origins, email delivery, scheduled maintenance, and durable private photo storage for a deployed installation. The blueprint currently pins Node 20.18.0; update that runtime to meet the Vite requirement above before deploying it.

Successful local builds and tests are not evidence of a verified production deployment. Live photo import also depends on authorized access to the upstream image host; missing photos use the bundled avatar fallback.

## Find your way around

```text
frontend/          Student experience, onboarding, and shared login
staff-frontend/    Staff dashboard, review, records, and configuration
backend/           Django API, models, imports, detectors, and tests
docs/screenshots/  Actual application screenshots used in this README
docs/planning/     Requirements, rules, and design decisions
docs/reports/      Anti-abuse design discussion
bin/               Deployment build script
```

For deeper context, start with the [product brief](PRODUCT.md), [requirements](docs/planning/requirements.md), [connected-app guide](INTEGRATION.md), [student frontend](frontend/README.md), and [staff frontend](staff-frontend/README.md). The original project specification and student/staff experience PDFs are in `docs/`.
