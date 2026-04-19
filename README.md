# HubIt! - Created by Phillip Deeley, Daniel Ferreira, Kaitong Zhang, and Mattia Perini

## Description
HubIt! is an online habit tracking platform designed to be operated via a web browser. Users can create, amend, and delete their own personal accounts, with the ability to log in and log out. Users can also add, track, remove, and view their personal habits from a range of available options. More information can be found by opening [How To Use](instructions.html) in a web browser.

The project is live on: https://hubit.atsblog.top

## Installation & Usage

> 1. Clone this repository.
> 2. Run `docker compose up --build -d`, the project will be deployed on port 80.
> 3. The database will be automatically initialised with tables, categories, habit templates, and a demo account if it is enabled.
> 4. Have fun!

If you are not using docker you will need to set environment variables and database manually, sql scripts are stored in docker\init.
### Environment Variables

The following environment variables can be configured in `docker-compose.yml` under the `hubit` service:

| Variable | Default | Description |
|---|---|---|
| `DB_HOST` | `db` | MySQL database host |
| `DB_PORT` | `3306` | MySQL database port |
| `DB_NAME` | `hubit` | Database name |
| `DB_USER` | `hubit` | Database username |
| `DB_PASS` | `hubit` | Database password |
| `ENABLE_DEMO_ACCOUNT` | `true` | Set to `true` to enable login with the demo account, when enabled you can log into this account with username `demo` and any password. |


To begin using HubIt!, open the [Home Page](index.html) by double clicking the file, or right-clicking and selecting 'Open With', before choosing a web browser application. Before accessing the site, you must agree to the Terms and Conditions displayed on the screen, and provide the details for a valid account. It is also possible at this stage to create an account. From here, the webpage has a very familiar navigation setup to other webpages the user may have visited previously. This [README.md](README.md) file and the [How To Use Page](instructions.html) should be every user's reference when unsure how to operate HubIt!.

## Support
This [README.md](README.md) file and the [How To Use Page](instructions.html) should be every users' reference when unsure how to operate HubIt!. For further support, contact one of the developers directly.

## Remaining Features
Due to time limitations, not all features are currently completed for HubIt!, although the platform functions without these 'Dream Features'. One such feature is the option for the user to receive email notification reminders about their habits. This has been partially implemented. Another such feature would be habit 'streaks'. Implementation of this has not yet begun.

Stronger age verification than what is currently in use on this project is also requried by law. If the project were to ever be used by a real user, an age verification API would be brought in and paid for to protect against legal repercussions.

## Contributing
HubIt! is currently not an open-for-contribution project, and therefore the webpage and all of its contents and intellectual property are owned, and to be edited only by Phillip Deeley, Daniel Ferreira, Kaitong Zhang, and Mattia Perini.

## Licenses & Rights
This project is not currently open source. All images used are royalty-free without the need for crediting the creators. The 'Hexaplex' font in use throughout the page is not free for commercial sites, and therefore is only a placeholder font which would be changed were the project to be released commercially. All other content is original intellectual property of Phillip Deeley, Daniel Ferreira, Kaitong Zhang, and Mattia Perini.

## Authors and acknowledgment
README.md written by Phillip Deeley. HubIt! written by Phillip Deeley, Daniel Ferreira, Kaitong Zhang, and Mattia Perini. Thanks to [makeareadme.com](https://www.makeareadme.com/) for this template.
