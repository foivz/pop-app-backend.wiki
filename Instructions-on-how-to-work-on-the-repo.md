# Instructions on various topics

The project's official language is English.
The code, UI, communications here on GitHub; everything is in English.

You can always kick-start your project by watching the video I recorded of me adding a store-creation functionality: https://youtu.be/-QIdN67dp6k

## IntelliJ
When writing code, it's of utmost importance for the code to be clean and neat.

Start off by always appending empty line with no white spaces on saving:
![slika](https://github.com/foivz/pop-app-backend/assets/11699688/fc927087-a392-4cc1-89ac-827fbdb7b02d)

After that, make sure that the code is formatted automatically on each save:
![slika](https://github.com/foivz/pop-app-backend/assets/11699688/414b1332-2c15-481a-97cd-a72586226b27)

## Developing

When developing, we create a new feature using the git-flow command `git flow feature`.
*     git flow feature start <name>
*     git flow feature finish <name>
*     git flow feature publish <name>
*     git flow feature track <name>
*     git flow feature checkout <name>
*     git flow feature  pull <remote> <name>

## Branching

Branch naming convention: _/feature/#_suggested-name_
For example: _/feature/1_register-user_

Using the git flow (after correctly initting it locally), a CLI command would look like this:
`git flow feature start 1_register-user`

Branches are **never** merged into the `main` branch directly! There should be a pull request for each branch and team members are QAs one to another. QA is performed by checking the Definition of Done (DoD) for each issue.

## Committing
Commit messages should follow the following convention:
- first line: commit message in imperative explaining what the commit does to the repository
- other lines: description if needed, what changes were made, why are they relevant, what caused them etc. followed by **(#`{issue_number}`)**

Example:
```
Handle POST request on /user/register
Enables user to register.
Without this commit it wasn't possible to register. (#1)
```

## Naming test methods
Test methods are named in a way that every first word is lower-case (standard camelCase).
* ✔️ `givenUserIsValid_whenDataRequestedIn_thenResponseContainsData()`
* ✔️ `ifUserInvalid_onDataRequest_throwsDataException()`
* ❌ `testGetData()` _(too little info on what's going on)_
* ❌ `userOk_dataRequest_ok()` _(too vague)_
* ❌ `givenUserIsValid_WhenDataRequestedIn_ThenResponseContainsData()` _(capital letters after underscores)_