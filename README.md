# Daily-News-project
# Daily News: Real-Time News Aggregator

A responsive web application that collects news from different categories and sources in one place. Users can browse live headlines, search any topic, choose a country, and open the original article on the publisher's website.

## About the Project

News helps people stay informed about events around them and across the world. Daily News brings real-time headlines together in one simple website, so readers do not need to visit many separate sites. The project fetches live data from a news API, displays it in a clean responsive layout, and includes a user registration and login system backed by a database.

## Features

- Top headlines from around the world
- Category filters: World, Nation, Business, Technology, Entertainment, Sports, Science, Health
- Search for any news topic
- Country selection (US, India, UK, Canada, Australia)
- Sign up and login for registered users
- Article summary page with a link to the full story on the original website
- Responsive design for phones, tablets and computers
- Custom 404 error page
- Response caching (5 minutes) to save API requests

## Technologies Used

| Area | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, Bootstrap 5, Jinja2 templates |
| Theme | Start Bootstrap "Clean Blog" |
| Database | MySQL |
| News data | Real-Time News Data API (RapidAPI) |
| Tools | VS Code, Git, GitHub |

## How It Works

1. A visitor opens the website or selects a category, country or search term.
2. The Flask server requests matching news from the RapidAPI service.
3. Results are cached for 5 minutes to reduce API usage.
4. The data is passed to HTML templates and shown on the page.
5. Clicking a headline opens a summary page (login required), with a button to read the full article on the original publisher's site.

## Project Structure

    daily-news/
    |-- app.py            (main Flask application)
    |-- templates/        (base, home, article, about, login, signup, 404 pages)
    |-- static/           (CSS, JavaScript, images)

## Screenshots

| Home Page | Login | Content |
|---|---|---|
| ![Home](screenshots/Home-page.png) | ![Login](screenshots/Login-page.png) | ![Content](screenshots/Content-page.png) |

## Database Design

A single `users` table stores: id, username, email, password, and created date.

## Note on Source Code

The source code is not published in this repository because it contains private configuration. This repository documents the design and features of the project.

## Limitations

- Only headlines and short summaries are shown. Full articles open on the original publishers' websites.
- News coverage depends on the RapidAPI service and its free plan limits.

## Future Improvements

- Save or bookmark favourite articles
- Password reset and email verification
- Dark mode
- Pagination or "load more" for older news
- Show times in the user's local time zone
- Deployment to a public host

## Author

**[Shailvee Sonkar]**
[Computer Science & Engineering]
[https://github.com/shailveesonkar]
