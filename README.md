# Reel Alert

Reel Alert is a website for finding theatrical re-releases and special screenings, and for learning which screens are actually worth the trip. Watching a movie in a full theater is hard to replace, and re-releases are easy to miss: exhibitors' home pages push the newest films, so an anniversary showing of a favorite can come and go unnoticed. Reel Alert collects those showings in one place and lets people report on how each theater's screens look and sound.

![Reel Alert home page](docs/home.png)

It was built as a final project for a web development course: a Node.js, Express and MySQL site with HTML, CSS and JavaScript on the front end.

## What it does

**Screenings.** A shared list of special showings: the movie, theater, date, time, format (35mm, 70mm, IMAX Film, IMAX Digital, Dolby Cinema, Standard Digital) and event type (Re-release, Anniversary, New restoration, Extended cut, Special guest, Double feature). Everyone can read every screening. The list can be filtered by format and event type, and a **Near me** option shows only theaters within a chosen distance of the user's home ZIP, nearest first.

![Screenings list](docs/screenings.png)

**Format Reports.** Reviews of a specific screen at a specific theater, with picture and sound ratings from 1 to 5 and an optional comment. This is the "which screen is worth the drive" part of the site.

![Format Reports](docs/reports.png)

**Re-Release Radar.** A heads-up list of older films and special events coming back to US theaters in the next three months, with posters and return dates. Each card links to a web search for showtimes and to an Add a screening form that is already filled in with the title, date and event type. See [How the Re-Release Radar works](#how-the-re-release-radar-works).

![Re-Release Radar](docs/radar.png)

**Profile.** Users can change their username and e-mail, set a home ZIP and travel radius (used by Near me), change their password, or delete their account.

**Theaters.** Screenings and reports share one table of theaters. A user either picks an existing theater or adds a new one while filling in a form. Each theater's coordinates are looked up once and stored.

## Accounts and access

- Registration and login use hashed passwords (bcrypt). Passwords are never stored as plain text.
- After login, the header shows "Signed in as <username>" and a Log out link on every page.
- The session lasts until the user logs out or closes the browser.
- Home and About are public. Screenings, Format Reports, Re-releases and Profile require login; logged-out visitors are redirected to the login page.
- Anything that adds, edits or deletes data is refused with a 401 error when the visitor is not logged in.
- Users can edit or delete only the rows they added. The server checks ownership on every request (403 for someone else's row, 404 for a row that does not exist), so hiding buttons is only a convenience.

## Tech stack

- Node.js and Express 5
- MySQL 8.0.16 or newer (uses CHECK constraints), accessed with `mysql2`
- `express-session` and `cookie-parser` for sessions, `bcryptjs` for password hashing, `dotenv` for configuration
- Server-rendered HTML (all pages are built in `views.js`), plus plain CSS and JavaScript in `public/`
- A light/dark theme toggle that remembers the visitor's choice

## Project layout

| File | Purpose |
| --- | --- |
| `main.js` | The server: routes, login and sessions, access control, database queries, and the daily background job |
| `views.js` | Builds the HTML for every page through one shared layout |
| `geocode.js` | Looks up coordinates for ZIP codes and theaters (US Census geocoder, Zippopotam.us) |
| `rereleases.js` | Finds older films returning to US theaters using the TMDB API |
| `fathom.js` | Reads upcoming special showings from Fathom Events' public series pages |
| `schema.sql` | Creates the database and all tables; safe to re-run |
| `seed.sql` | Optional sample data: a placeholder user, four sample theaters, five screenings and three reports |
| `public/css/`, `public/js/` | Stylesheets, theme toggle and the delete-confirmation prompt |
| `docs/` | Screenshots used in this README |
| `.env.example` | The settings the server expects |

## Setup

**Requirements:** Node.js 18 or newer (the server uses the built-in `fetch`), and MySQL 8.0.16 or newer.

1. **Clone and install**
   ```
   git clone https://github.com/kduggan210/reel-alert
   cd reel-alert
   npm install
   ```

2. **Create the database.** Run `schema.sql` in MySQL Workbench or the `mysql` client. It creates the `reel_alert_db` database and every table. To load the sample data as well, run `seed.sql` once, on a fresh database only.

3. **Create your `.env`.** Copy `.env.example` to `.env` and fill it in:
   ```
   DB_HOST=localhost
   DB_USER=your_mysql_user
   DB_PASSWORD=your_mysql_password
   DB_NAME=reel_alert_db
   DB_PORT=3306
   SESSION_SECRET=a_long_random_string
   TMDB_READ_TOKEN=
   ```
   `SESSION_SECRET` is required, and the server will not start without it. `TMDB_READ_TOKEN` is optional (see below). Never commit `.env`; it is listed in `.gitignore`.

4. **Start the server**
   ```
   node main.js
   ```
   (On Windows, `start.bat` does the same.) Then open http://localhost:3000, register an account and log in.

## How the Re-Release Radar works

A background job runs a few seconds after the server starts and then once a day. It saves its results in the database, so visiting the page never calls an outside site.

1. **TMDB.** The job asks The Movie Database for films with a US theatrical date in the next 90 days and a meaningful number of votes, then reads each film's worldwide release dates. If a film's earliest theatrical date anywhere is more than two years old, the upcoming US date is treated as a re-release. This needs a free TMDB API Read Access Token in `TMDB_READ_TOKEN`. Without one, this part is skipped and the rest of the site works normally.
2. **Fathom Events.** TMDB lists films, not distributor events, and it misses many one-off anniversary screenings. So `fathom.js` also reads Fathom's public series pages (Big Screen Classics, Studio Ghibli Fest, Baz Luhrmann), picks out each release's title and dates, and works out the year, since Fathom's dates do not include one. This needs no token and makes one request per second.
3. **Merging.** A film found by both sources appears once, with the TMDB poster and year plus Fathom's extra dates and a link to its details and tickets.

To check what the Fathom reader finds without starting the site, run `node fathom.js`.

**Limits.** The radar says that a re-release is coming, not which theater is showing it; neither source provides theater-level showtimes. That is why each card links to a showtimes search and to the Add a screening form, so users can record the showing themselves. The Fathom reader reads public web pages rather than an official feed, so a redesign of Fathom's site could stop it from finding events (the server logs a warning, and previously saved rows are kept). Events that neither source lists still have to be added by hand.

## Security notes

- Every database query uses parameter placeholders, so user input never becomes part of the SQL text.
- All user-supplied text is HTML-escaped before it is placed in a page.
- The owner of a new row always comes from the logged-in session, never from a form field.
- The session cookie is `httpOnly` and `sameSite=lax`. Set `secure: true` in `main.js` if the site is ever served over HTTPS.
- Deletes are POST requests with a confirmation prompt, so a link or page refresh can never delete anything.
- Deleting an account also deletes that user's screenings, reports and preferences (foreign keys with `ON DELETE CASCADE`).

## Credits

- Film data and posters: [The Movie Database (TMDB)](https://www.themoviedb.org/). This product uses the TMDB API but is not endorsed or certified by TMDB.
- Special-event dates: public listings from [Fathom Events](https://www.fathomentertainment.com/), which is not affiliated with this project.
- ZIP and address lookups: the U.S. Census Bureau geocoder and [Zippopotam.us](https://api.zippopotam.us/).

## Author

Kyele Duggan. Contact: [GitHub](https://github.com/kduggan210)
