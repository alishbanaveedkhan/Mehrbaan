# Mehrbaan

Mehrbaan ("kind" in Urdu) is a blood donation network for Karachi, Pakistan. It connects verified hospitals, blood banks, donors and patients in one place, so people can find safe blood faster.

## Features

- **Urgent request slideshow:** open requests are shown to donors, with the nearest eligible donors asked first
- **Blood map:** blood banks, hospitals and eligible donors on a map of Karachi, with stock for each blood group and a live "track my location" option
- **Four portals:** separate dashboards for donors, patients, hospitals and blood banks
- **Donor eligibility:** a 90-day countdown to the next eligible donation, and privacy controls for donation history
- **Requests and chat:** send and accept blood requests, then chat with the other side, with read receipts, mute, block and report
- **Community forum:** post needs, events and stories, with likes, comments, replies, reposts and direct messages
- **Info pages:** About, News and stories, Volunteers, Careers, Info desk (FAQ and complaint form), Contact, Terms, Disclaimer, Privacy policy and Cookies, plus a cookie banner

## Status

This is a front-end prototype. It runs as a single `index.html` file with no build step, and all data (people, stock, requests) is sample data stored in the browser's local storage. A backend (ASP.NET Core with SQL Server is planned) is needed before real use.

## Run it

Open `index.html` in a browser. Demo accounts use the password `demo123`.

## Disclaimer

Mehrbaan is not an emergency service or medical advice. In an emergency, go to the nearest hospital. Eligibility guidelines shown are general and the blood bank's screening makes the final decision.
