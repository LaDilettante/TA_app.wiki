# Add authenticated users

- Sign in to heroku, add contributors email

# Wipe old database

In the terminal, from the root directory

- Reset the database: `heroku pg:reset DATABASE_URL`. Confirm.
- Re-create the database schema: `heroku run rake db:migrate`.
- Rename the site: `heroku apps:rename new-site-name`

# Heroku basics

- Open a terminal `heroku run console`. `Ctrl + D` to detach.
