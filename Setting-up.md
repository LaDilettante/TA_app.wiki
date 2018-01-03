## Introduction

The TA_app is a Rails app following the Model-Viewer-Controller (MVC) framework, hosted on Heroku. In a typical MVC application you will find these three fundamental parts:

1. Data (Model)
2. An interface to view and modify the data (View)
3. Operations that can be performed on the data (Controller)

The MVC pattern, in a nutshell, is this:

1. The model represents the data, and does nothing else. The model does NOT depend on the controller or the view.
2. The view displays the model data, and sends user actions (e.g. button clicks) to the controller.
3. The controller provides model data to the view, and interprets user actions such as button clicks. The controller depends on the view and the model. In some cases, the controller and the view are the same object.

(Source:  [What is MVC? by Tom Dalling](http://www.tomdalling.com/blog/software-design/model-view-controller-explained/))

All of these codes are contained in `TA_app > app > controllers / views / models etc.` I anticipate that a new teaching assistant only ever needs to be familiar with:

- `app > helpers > application_helper.rb` to edit side-wide helper functions, namely site_name
- `app > views > user_mailer` to edit the emails sent to users 
- `app > views > static_pages` to edit the static information on the site, such as About, Contact, etc.

## Prerequisites

- Set up [Heroku Command Line Interface](https://devcenter.heroku.com/articles/heroku-cli)
- Set up git (so that you can push changes to Heroku)
- Install Ruby on Rails (Good idea to go through the "Getting started" document on the Heroku website once you've installed RoR)

## Editing the Site

1. Clone the code repository `heroku git:clone -a myapp` (for instance, the app name for Spring 2017 MLE is ps733-s17, so type that app name instead of 'myapp')
2. After making any change to the code:
 - `git commit -a -m "Insert description of changes here"`
 - `git push heroku master` to push the change to go live on Heroku
 - (Optional, but recommended) `git push origin master` to push the change to Github repository so that you can see the code changes plus have a backup

**Why push the change to both Heroku and Github?** If you run `git remote --verbose`, you will see that the code repository has two remote repositories, `heroku` and `origin`. 
- `heroku` is where the live site lives. You push changes to this repository if you want the live site to change.
- `origin` is the Github repository of the code. You push changes to this repository if you want the code changes to be stored on Github. By default, `origin` points to [this Github repository](https://github.com/LaDilettante/TA_app.git). Thus you need to be added as a collaborator on this Github repo in order to push changes.

3. Some of the configs (in the form of secret environment variables) are stored on Heroku's setting page. These include: SendGrid username and password, S3 storage bucket name, access key ID, secret access key (under the anh.le91@gmail.com Amazon account). There is no need to edit these -- ask Anh Le if there's a problem.

## Setting up

### Starting from an existing site hosted on Heroku

With a site already set up, we only need to wipe the old students' data and make minor changes such as site name, contact information, etc.

1. Wipe old database. In the terminal, from the root directory
- Reset the database: `heroku pg:reset DATABASE_URL`. Confirm.
- Re-create the database schema: `heroku run rake db:migrate`.
2. Rename the app and URL on Heroku: `heroku apps:rename new-site-name`.

If you change the app name, you also want to to:

1. Edit the how the site name appears in `app > helpers > application_helper.rb > full_title / site_title`. After editing these helper functions, the site name will change across the app.
2. Edit mailer host in `config > environments > production.rb > config.action_mailer.default_url_options = { host: "mysiteurl.com" }`. This is because emails sent to user contains links to our site (e.g. Click here to view your score). For such links to work after we change the site name, we need them to use our new site name instead of the old one.

Finally, edit any static information if necessary in `app > views > static_pages`

## Heroku basics

- Open a terminal `heroku run console`. `Ctrl + D` to detach.
