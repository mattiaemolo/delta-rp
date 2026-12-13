<p align="center">
  <img src="assets/social.png" alt="Delta — FiveM Roleplay Site and Staff Review Bot banner" width="100%">
</p>

# Delta — FiveM Roleplay Site and Staff Review Bot

Community site and staff review bot for an Italian FiveM roleplay server.

| Status | Year | Role |
|---|---|---|
| Completed | 2025 | Developer |

## About

Delta is the website and Discord side of an Italian FiveM roleplay community. The site is PHP with MySQL. It has a landing page with a countdown, Discord login, the rules page, interview scheduling and monitoring, faction assignment, a character ID card page and an admin area.

The staff review bot is a discord.js 14 bot with an Express 5 API. A web page lists the staff and members of the Discord guild and collects reviews through a form. The reviews reach Discord, where staff approve or reject them with buttons. Timed sanctions remove their role again when they expire.

Private data such as ban lists, logs and configuration files is not part of this entry.

## Highlights

- Staff and member lists read from the Discord guild and served to a review page
- Reviews reach Discord, where staff approve or reject them with buttons
- Timed sanctions remove the role automatically when they expire
- Discord login and an interview flow for the community site
- Ban and unban handling, with an IMAP mailbox check

## Stack

- Languages: JavaScript, PHP, HTML, CSS
- Tools: discord.js 14, Express 5, MySQL, PHP, Discord OAuth2, IMAP

## Previews

![Delta preview](previews/cover.webp)

## Notes

The source code is private. This repository is a showcase: a description, the feature list, the stack and screenshots.

---

More projects on the [GitHub profile](https://github.com/mattiaemolo).
