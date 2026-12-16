# TicketChance

Will your waitlisted train ticket confirm? A web app that estimates the chance and says what to do next.

**Try it: https://ticketchance.onrender.com**

This is a portfolio demo. It runs on made-up sample data, is not connected to Indian Railways, and should not be used to plan real travel. The first visit can take about a minute while the free server wakes up.

![Opening screen](screenshots/home.png)

The opening screen shows Vande Bharat and Rajdhani trains taking turns, under a sky that follows your clock.

## What it does

- **Before you book:** enter your cities, train, class, date and passengers to see the waitlist you would get, the chance, the reasons behind it, whether tatkal is worth trying, and other trains on your route.
- **Check my PNR:** see the chance for a ticket you already hold, each passenger's status, and the train's position on the day of travel.

Sample PNRs to try: `4528193067`, `2417650938`, `8341926507`, `6254019388`.

![Before you book](screenshots/before-you-book.png)

| Desktop | Phone |
|---|---|
| ![Check my PNR on desktop](screenshots/desktop.png) | ![Check my PNR on a phone](screenshots/phone.png) |

## Built with

FastAPI, scikit-learn (logistic regression), Tailwind CSS and plain JavaScript.

I chose the idea, features, stack and look, and used AI (Claude) as a coding assistant along the way.

The source code is private.
