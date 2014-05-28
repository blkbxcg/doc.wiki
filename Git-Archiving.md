Being an agency with lots of project turnover (and having a limited amount of available private repos on GitHub), it makes sense to regularly archive sunsetted projects to free up space on our GitHub account. Fortunately, this is made easy due to the distributed nature of Git.

## Archiving

When a project is closed, finished, and no longer needs to be available for updates, it can be backed up with the following steps:

- Make a bare clone of the repo: `git clone --bare <repo_url>`
- Zip up the repo folder
- Store zip file in an appropriate backup storage system (with geo-redundant offsite replicas)

These steps will fully backup the project repo, including all its branches and history.

Be aware, however, that GitHub issues and pull requests are strictly tied to the GitHub project, so they will not be backed up. The exception is wikis. GitHub wikis are actually repos themselves, so if a project has any wikis, they should also be backed up with the same steps as above.

Once everything has been fully backed up and secured, the project can be safely deleted from GitHub.

## Restoring

If an archived project needs to be restored, it is fairly easy to get it back onto GitHub. Just follow these steps:

- Create a new repo on GitHub, but **do not** initialize it with a README, `.gitignore`, or license
- Unzip the archived project, and navigate to it on the command line
- Push it to the new repo on GitHub with: `git push --mirror <repo_url>`

The project should now be fully restored on GitHub. If the project had wikis, repeat the above steps for the wikis repo.

To work on the restored project, simply make a fresh clone of the GitHub repo and work as you normally would.