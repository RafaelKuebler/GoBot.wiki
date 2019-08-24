# Environment variables
- **DB**
  - 0: Do not use any database
  - 1: Default, use the heroku Postgres database
- **MODE**
  - DEBUG: Starts the app using long polling (thus has to be running constantly)
  - TEST: Meant for unit tests, autmoatically sets DB=0
  - RELEASE: Starts the app using a webhook, meant for running on heroku
  - GUI: Meant for debugging of go game logic using the GUI
  - an error is thrown if no mode is specified, stopping the app
- **TOKEN**: The Telegram bot token 

## Running modes
- **Only local GUI:**
  - MODE=GUI
  - python gui.py
- **Local with local DB:**
  - MODE=DEBUG
  - TOKEN=*token for the telegram bot*
  - python start.py
- **Local without DB:**
  - MODE=DEBUG
  - DB=0
  - TOKEN=*token for the telegram bot*
  - python start.py
- **Heroku:**
  - DATABASE_URL=*associated heroku DB* (created automatically)
  - HEROKU_APP_NAME=gosensei
  - MODE=RELEASE
  - TOKEN=*token for the telegram bot*