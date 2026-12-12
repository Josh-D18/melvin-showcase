# Melvin | The Melvin Report

Melvin is an AI-assisted sports analytics project. It turns NFL schedule, player, and matchup data into explanations fans can use to understand a game before kickoff.

[Visit The Melvin Report](https://themelvinreport.com/)

## What’s live

- **NFL Schedule and Game Detail:** Browse the slate and open a game to see team context, venue, and kickoff conditions where available.
- **Matchup Indicators:** See favorable, neutral, or unfavorable matchups across position groups. An indicator describes the matchup, not who will win or how often a player will get the ball.
- **Passing zones:** Explore where quarterbacks throw and how that relates to receiver usage and opposing coverage, where charted data is available.

## From football reasoning to a calculation

Say a pass rusher faces a backup tackle. A player rating tells us something about each player, but not how often they’ll line up against each other, whether the tackle will get help, or how the quarterback will respond to pressure. Melvin separates player quality from opportunity and matchup context so a favorable matchup doesn’t automatically become a volume prediction.

I translate football questions into model specifications and use AI to help implement and review versioned calculations. The customer app serves results through APIs rather than running the model in the browser.

## Built with

- **Next.js, React, and TypeScript** for the customer app and football data endpoints
- **MongoDB** for application data
- **Netlify** for production and deploy previews

## In development

Friends and referral rewards, newsletter signup, and Sports Card checkout are being tested separately from the live customer experience. Memberships and additional sports are planned.

This repository is a public overview. Application code, raw data, and internal model details are not included.
