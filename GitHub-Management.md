GitHub is great, but it also holds a lot of sensitive info, so it should be properly managed and maintained.

## Organizations

GitHub breaks down into users and organizations. Every human (and perhaps robots) has user accounts. Organizations are not accounts themselves, but rather are made up of users. Users can belong to more than one organization, and can also customize their settings on a per-organization basis.

## Teams

Organizations break up into teams. Teams make it easy define permissions and visibility among an organization.

Teams can have both users and repos added to them. When a user is on a team, that user has access to the repos on that team. Teams themselves have four levels of permissions - read, write, admin, and owner. You can read in detail about these permissions [here](https://help.github.com/articles/what-are-the-different-access-permissions#organization-accounts), but for the most part, our teams will be set to the "write" permission.

Our BLKBX org team strategy breaks into two groups:

### Permanent teams

The permanent teams are used to define broad employee categories. They are "Owners," "BLKBX," "Developers," "Designers," "Producers," and "Freelancers".

- **Owners** - This is actually a builtin team for GitHub, and it contains users that are granted the "owner" permission. Discretion should be used with how many users are added to this team.
- **BLKBX** - This is the company-wide team. All company employees should be added to this team.
- **Developers** - This is the team for developers. It has "admin" permissions, and all internal company repos (like [Hubot](https://github.com/blkbxcg/hubot)) should be added to it.
- **Designers** - This is the team for designers. It has "read" permissions.
- **Producers** - This is the team for producers. It has "read" permissions.
- **Freelancers** - This is the team for freelancers. It has "read" permissions.

These teams are mostly used as a way to keep track of user accounts and their roles in the company.

## Project teams

To effectively manage who can view/work on what project, every project should have a team made for it as well.

Upon making a new project, head over to the teams and make a new team. The team should have the same name as the project repo to make it easy to know which repo the team is associated with. Give the team "write" permissions, and add all of the people who will be working on the project (developers, designers, producers, and freelancers). Finally, add the project repo to the team.

With this system in place, users (especially freelancers) will only be able to see and have access to the projects they are working on, which protects the rest of BLKBX's projects from unauthorized access.