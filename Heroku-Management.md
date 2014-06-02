Heroku serves as host to our web sites and apps. It is fairly self-sufficient (one reason we use it), but it still requires a small amount of management and maintenance.

## Master account

Heroku operates under an account/collaborator model. BLKBX has its own Heroku account, which serves as the master account for all BLKBX apps. All BLKBX apps are created by the BLKBX Heroku account, but the the account should only be used for administration, not normal work. All working with BLKBX Heroku apps should be done with individual user accounts added as collaborators.

## Collaborators

Every Heroku app can have collaborators added to it that grants other Heroku users access to work with the app. We follow the collaborator model, as it gives us multiple benefits. It simplifies working for developers (since they do not need to switch accounts to work on multiple apps) and it creates refined control over who has access to what apps.

## Creating apps

To create a new Heroku app, simply login to the master account, navigate to the `Apps` page, and click `Create a new app`.

All Heroku apps (globally) need a unique name, so we follow the convention of prepended "blkbx-" to the front of all app names. This greatly reduces the chance of a name collision happening. App names should be all lowercase, and dashes should be used instead of spaces.

Once an app is created, make sure to add all of the users who will be working on it as collaborators, and send them the Git repo URL so they can add it as a remote to their local repos.

## Environments

Standard development workflow should use at least 2-3 environments to separate out different versions of the app. It is suggest to make the following versions for every app:

- `development` - An internal testing sandbox that represents the edge version of the app (this link should not be given to clients)
- `staging` - A client-facing environment that is used for reviews and testing before shipping
- `production` (if necessary) - The live app environment

Every environment is actually a separate app on Heroku. To keep a logical naming scheme, we append the environment name to the app name (ie. "blkbx-awesome-app-development").

## Forking

To simplify spinning up new environments or test apps, Heroku provides a feature called "[Heroku Fork](https://blog.heroku.com/archives/2013/6/27/heroku-fork)." With a single command, an app can be duplicated:

`heroku fork -a sourceapp targetapp`

## Docs

This wiki barely scrapes the surface of Heroku. Read through [Heroku's documentation](https://devcenter.heroku.com/) to learn more about the service and its features.