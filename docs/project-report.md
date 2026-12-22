# Project Report: Daily News, a Real-Time News Aggregator

**Author:** [Shailvee Sonkar]
**Course :** [Computer science & Engineering]
**Year:** 2026

---

## 1. Abstract

Daily News is a responsive web application that collects news from many categories and sources and presents it in one place. It uses Python Flask for the server, a real-time news API from RapidAPI as the data source, and a MySQL database to store registered users. Visitors can browse top headlines, filter by category, search any topic, choose a country, and open the original article on the publisher's website. The project demonstrates API integration, dynamic web pages, user authentication and responsive design.

## 2. Introduction

News helps people understand events in their city, country and the world. It supports better decisions in daily life, business, education and politics. Today news is published on thousands of websites, and readers must visit many of them to get a complete picture. A news aggregator solves this by gathering headlines from many publishers into a single, easy-to-use page. This project builds such an aggregator using modern web technologies.

## 3. Problem Statement

Readers who want to follow several topics must open many different news websites, each with its own layout, advertisements and navigation. This wastes time and makes it hard to compare coverage or find a specific topic quickly. There is a need for a simple, fast and clean website that brings news from different categories together and lets users search and filter it.

## 4. Objectives

- To collect news headlines from different categories and sources in one place.
- To let users search any topic and choose the country of the news.
- To display live, recent news that refreshes automatically.
- To provide user registration and login.
- To build a clean design that works on phones, tablets and computers.
- To learn and apply Flask, REST APIs, MySQL and template inheritance.

## 5. Scope of the Project

**Included:**
- Top headlines and category-wise news
- Keyword search and country selection
- Article summary page with a link to the original source
- User sign up, login and logout
- Responsive layout and a custom error page

**Not included:**
- Full article text (it belongs to the publishers, so the site links to them)
- Comments, likes or social sharing
- Mobile app version
- Personalized recommendations

## 6. Existing System vs Proposed System

| Existing system | Proposed system (Daily News) |
|---|---|
| User visits many news websites separately | One website for many sources |
| Different layouts and advertisements everywhere | One clean, consistent layout |
| No single place to search across publishers | Search any topic in one box |
| Hard to switch region quickly | Country selector |

## 7. Technologies Used

| Area | Technology | Purpose |
|---|---|---|
| Backend | Python, Flask | Handles requests, fetches news, controls pages |
| Templates | Jinja2 | Builds HTML pages with dynamic data |
| Frontend | HTML, CSS, Bootstrap 5 | Layout and responsive design |
| Theme | Start Bootstrap "Clean Blog" | Ready-made blog design |
| Database | MySQL | Stores user accounts |
| Data source | Real-Time News Data API (RapidAPI) | Supplies live news |
| Tools | VS Code, Git, GitHub | Development and version control |

## 8. System Architecture

The system has four parts that work together:

1. **Browser (client):** the visitor opens pages and clicks buttons.
2. **Flask application (server):** receives the request, decides what to do, and returns a page.
3. **News API (external service):** the server asks it for news matching the category, country or search term.
4. **MySQL database:** stores registered users and is checked during login.

Flow of a typical request:

    Visitor -> Flask server -> News API -> Flask server -> HTML template -> Visitor

## 9. Modules

**9.1 News Fetching Module**
Sends requests to the news API and receives headlines with title, summary, source, image, time and link. If the main headline service returns nothing, it falls back to the search service so the page is not empty. If the API fails, a friendly notice is shown instead of an error.

**9.2 Caching Module**
Saves each result for 5 minutes. Repeated visits within that time are served instantly, which makes the site faster and protects the limited number of free API requests.

**9.3 Search and Filter Module**
Lets users pick a category, choose a country, or type any keyword. The page title and results update to match.

**9.4 Authentication Module**
Provides sign up, login and logout. It checks that the username is unique, the email is valid, the password is long enough and both password entries match. After login, the user's name appears in the menu.

**9.5 Article Page Module**
Shows the headline, source, publishing time and a short summary. A button opens the full story on the original publisher's website in a new tab. This page is available to logged-in users.

**9.6 Error Handling Module**
A custom 404 page guides users back to the home page when a link is wrong.

## 10. Database Design

One table named **users**:

| Field | Type | Description |
|---|---|---|
| id | Integer | Unique number, auto-generated |
| username | Text (50) | Unique name chosen by the user |
| email | Text (120) | Unique email address |
| password | Text (255) | The user's password |
| created_at | Timestamp | Date and time of registration |

## 11. Workflow

1. The visitor opens the home page and sees top headlines.
2. The visitor selects a category, a country, or searches a topic.
3. The server returns matching news.
4. The visitor signs up or logs in.
5. The visitor clicks a headline to see its summary.
6. The visitor clicks "Read full article" to read the complete story at the source.

## 12. Key Features

- Real-time headlines that refresh every 5 minutes
- Eight news categories plus top headlines
- Five country options
- Search across any topic
- Secure form checks during sign up
- Responsive menu that collapses on small screens
- Images shown with each story when available
- Direct link to the original publisher

## 13. Testing

| Test | Expected result | Result |
|---|---|---|
| Open home page | Top headlines appear | Pass |
| Click a category button | News changes to that category | Pass |
| Search "technology" | Matching news appears | Pass |
| Change country | Region-specific news appears | Pass |
| Sign up with valid details | Account created, redirected to login | Pass |
| Sign up with an existing username | Error message shown | Pass |
| Login with wrong password | Error message shown | Pass |
| Login with correct details | Username shown in menu | Pass |
| Open article while logged out | Redirected to login page | Pass |
| Open a wrong address | Custom 404 page appears | Pass |
| View on a phone-sized screen | Layout adjusts correctly | Pass |

## 14. Limitations

- Only headlines and short summaries are available; full articles are on the publishers' websites.
- News coverage and request limits depend on the news API's free plan.
- Passwords are stored as plain text in the database for demonstration purposes. A real application must store hashed passwords.
- No password reset or email verification yet.
- The site is run locally and is not yet deployed online.

## 15. Future Enhancements

- Store passwords securely using hashing
- Save or bookmark favourite articles for each user
- Password reset and email verification
- Dark mode
- "Load more" button to see older news
- Show times in the visitor's local time zone
- Deploy the site to a public hosting service
- Keep secret keys in environment variables instead of the source file

## 16. Learning Outcomes

- Building a web application with Flask and its routing system
- Using a REST API with headers and parameters
- Template inheritance with Jinja2 to avoid repeated code
- Connecting Python to a MySQL database
- Handling forms, sessions and user login
- Making responsive pages with Bootstrap
- Debugging common errors such as missing templates and broken links
- Using caching to reduce API calls

## 17. Conclusion

Daily News shows how several technologies can work together to solve a simple, real problem: getting news from many sources in one place. The project collects live headlines through an API, lets users search and filter them, and supports registered users through a database. It is fast, responsive and easy to use, and it points readers to the original publishers for full stories. With future improvements such as secure password storage, bookmarks and online deployment, it can grow into a complete news platform.

## 18. References

- Flask documentation: https://flask.palletsprojects.com
- Bootstrap documentation: https://getbootstrap.com
- Start Bootstrap, Clean Blog theme: https://startbootstrap.com/theme/clean-blog
- RapidAPI Hub, Real-Time News Data API: https://rapidapi.com
- MySQL documentation: https://dev.mysql.com/doc
