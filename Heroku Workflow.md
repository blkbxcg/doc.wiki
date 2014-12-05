Heroku is a powerful PaaS with numerous features. Although we've covered administering Heroku in our [Heroku Management wiki](https://github.com/blkbxcg/blkbxcg/wiki/Heroku-Management), here are some tips on using Heroku and a generally successful workflow.

## Staging process for Admins
1. Create github repo
2. Create heroku instance with Admin account (add Heroku user also via "access")
3. Setup github repo with appropriate heroku configs ( https://github.com/blkbxcg/heroku-configs )
4. Push to heroku to test.

## Staging process for developers
1. Send kent.bute [at] blkbxcg.com your github username (http://github.com/[username]) to get access to repo.
2. Clone your repo from blkbx gihub.
3. Sign up for heroku (http://www.heroku.com/)
4. Download the heroku toolbelt (https://toolbelt.heroku.com/) and log in.
5. Setup heroku as a remote for the github project you cloned ‘git remote add heroku git@heroku.com:[heroku instance name usually prefixed with blkbx-].git'
6. Push to heroku remote ‘git push heroku master’ to upload your build.
7. Email kent.bute [at] blkbxcg.com the email you used to sign up for heroku if you have not been granted access to the heroku remote.
8. Preview on http(s)://[heroku instance name usually prefixed with blkbx-].herokuapp.com

###Things to keep in mind.
* Do not do a ‘git pull’ or ‘git fetch’ from heroku remote, only fetch and pull from origin master.
* Use ‘git push —force heroku master’ if you are running into errors pushing to heroku.
* Only push the master branch to heroku
* Do not reset hard if you’ve already pushed those commits up to origin master.  Only roll forward.
* Alway push to origin master so that other developers can access your code and only push to origin master when the project is not in a broken state.
* Github have issues with getting pushed large assets.  If your project have assets greater than 1mb, please consider breaking out those assets and sending them through other delivery methods.  

## Heroku Toolbelt

Heroku is mostly used via the command line, so to properly use Heroku, you'll need to install the [Heroku Toolbelt](https://toolbelt.heroku.com/). The Heroku Toolbelt is a collection of CLI apps that provide access to all of the Heroku functionality you'll need to use.

## Deploying

Deploying to Heroku is a simple as a `git push`. Heroku deployments are trigger by a [post-receive hook](http://git-scm.com/book/en/Customizing-Git-Git-Hooks#Server-Side-Hooks), so once you push to the Heroku app's Git repo, deployment will automatically happen.

To set up a project for Heroku deployment, you'll want to add the Heroku repo URL as a `remote` to your local project repo. It is suggested you give these remote(s) logical names - for instance, if setting up multiple environments, call the development app remote "development" so that deploying would be: `git push development master`.

Keep in mind that you can deploy any branch to Heroku, which can be very useful for testing new features. Be aware, however, that Heroku will only deploy the `master` branch, so if you want to deploy a different branch, you'll have to slightly alter the push command:

`git push remote local-branch:remote-branch`.

So deploying the `develop` branch to the `development` Heroku app would look like this:

`git push development develop:master`

Also keep in mind that while Heroku uses Git for deployment, it should not be treated as the collaborative Git repo - that is reserved for our GitHub repos. You should never be pulling from Heroku, only pushing. As such, there may be times a push to Heroku is rejected because it is not `fast-forward` - this can happen when multiple test branches have been pushed to the same app. In this rare instance, it is okay to do a "force push": `git push -f remote branch`. **Force pushing is never okay to do to GitHub, only Heroku!**

## Config vars

Heroku supports setting [config vars](https://devcenter.heroku.com/articles/config-vars) for apps. Config vars are variables accessible to the app runtime. They are beneficial for storing sensitive information that is not appropriate to put into the app code itself (keys, passwords, credentials, etc). Setting a config var is easy:

`heroku config:set NAME=value`

All config var names should be uppercase and use underscores instead of spaces. Unsetting a config var is equally as easy:

`heroku config:unset NAME`

If you'd like to see all of the config vars for an app:

`heroku config`

## Add-ons

Heroku approaches adding additional functionality to apps through a platform of [Heroku Add-ons](https://addons.heroku.com/). Add-ons range from databases to logging, from search to email. There are many third-party add-ons, in additional to some Heroku-provided add-ons.

One of the most common add-ons that'll be used is for datastores. To add a database to an app, simply [find the desired database add-on](https://addons.heroku.com/#data-stores), select the tier, and add it to the app. Once you do so, the database credentials will be made available to the app through the `DATABASE_URL` config var.

## Processes and scaling

One of the humongous benefits of using Heroku is that is provides brain-dead easy scaling. Once deployed, you can check on an app's processes by running:

`heroku ps`

This command will show you the state of all running processes (whether they're `up`, `crashed`, `starting`, etc).

There may come a time when an app requires more than one instance. When an app is only running on a single instance, it will "go to sleep" when not accessed for a while. This is clearly undesirable for a production application. Additionally, a production application should have at least two instances as it provides the needed fallback to ensure it will have reliable uptime for users. Here's how you scale the web instances of an app to 2:

`heroku ps:scale web=2`

You can read more about process scaling [here](https://devcenter.heroku.com/articles/scaling).

## Logs

Heroku stores the outputted logs for an app, made available to you through the CLI. To retrieve the logs, simply run:

`heroku logs`

You can read more about Heroku's built-in logs [here](https://devcenter.heroku.com/articles/logging).

Heroku also has many [logging add-ons available](https://addons.heroku.com/#logging) as well.

## Bootstraps

Be sure to check out [blkbxcg/bootstrap](https://github.com/blkbxcg/bootstrap) to find starter templates for Heroku-ready apps.

## Docs

This wiki barely scrapes the surface of Heroku. Read through [Heroku's documentation](https://devcenter.heroku.com/) to learn more about the service and its features.