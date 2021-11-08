The weekplanner is an application to create and maintain a week schedule of a citizen. This schedule shows a plan of the activities due for the day/week of a citizen and is essentially an important tool. It is a digitisation of an already existing week plan that the guardians maintain on a pin-up board at the institutions. The weekplanner repository contains the Flutter Weekplanner application that is used to compile to both iOS and Android devices.

The weekplanner repository is the frontend part of the project, which connects with the api-client and the web-api repository. 

Inorder to further your knowledge about the repository and how to use it when developing, please feel free to read the following information.

# Repository setup
- [Setting up local development](https://github.com/aau-giraf/weekplanner/wiki/Local-development)
- [Using the workflows](https://github.com/aau-giraf/weekplanner/wiki/Workflows)
- [Environments](https://github.com/aau-giraf/weekplanner/wiki/Environment)

## Guidelines for repository
- Hvad ligger der i de forskellige mapper?
- Hvor skal de forskellige ting lægge?
- Hvordan skal Flutter bruges lige i dette projekt?

# Pull-requests
For this repository pull-requests are created whenever a feature needs to be merged with the develop-branch. For each pull-request you will need two people from your semester to approve your code. 
> These reviewers will be added automatically if you followed this [Github setup guide](https://github.com/aau-giraf/.github/blob/main/wiki/about/github.md)

*If you wanna learn more general information about pull-requests and issues please see the following guide: [Github setup guide](https://github.com/aau-giraf/.github/blob/main/wiki/about/github.md)*

## Creation
When creating a pull-request it will by default use the PR-template in the .github repository. Inorder to make it easier for the reviewers to see what you created, please fill out the template.
> For ease please link the concerned issue in the "fixes"-mark in the template

*If you wish to edit the default template it can be found here: [PR template](https://github.com/aau-giraf/.github/tree/main/.github)*

## Review
When reviewing a pull-request please copy the following review-template into a comment in the pull-request, and use it as a guideline to whether or not you should approve a given pull-request.

### PR review template
```
## Environments
- [ ] The main.dart files environment is set to **environments.dev.json**
- [ ] The **environments.local.json** file has the following default values:
	{ \
	"SERVER_HOST": "https://srv.giraf.cs.aau.dk/DEV/API", \
	"DEBUG": true, \
	"USERNAME": "Graatand", \
	"PASSWORD": "password" \
	}

## Code
### Code Design
- [ ] The code is in the right place? (Both in terms of folder structure and class structure)
- [ ] The code is not over-engineered. Examples of over-engineering: Implemented behavior for future problems     
- [ ] This code could not, to the best of my knowledge, have reused existing code
- [ ] The code does not introduce functionality that is unnecessary for solving the problem

### Code Readability
- [ ] Names are meaningful and self-documenting
- [ ] It is understandable, by reading the code, what it does
- [ ] The code is simple and readable. i.e. it contains no \"hack\", or obscure solution   

### Code Maintainability
- [ ] All the added code has been properly commented

**Only check one of the items below:**
- [ ] The functionality does **not** need to be covered by tests
- [ ] The functionality needs to be covered by tests

**Only check these if the functionality needs to be covered by tests:**
- [ ] All functionality is covered by tests
- [ ] The tests have sensible names
- [ ] By reading the tests you know what they cover
- [ ] The tests cover sensible cases. Both happy paths and exception paths
- [ ] The tests cover the full functionality. i.e., the tests fail if some of the requested functionality is missing

## Functionality

For this part, open the app, and check the following:
- [ ] The features that the code claims to implement, are actually implemented
- [ ] The feature does not appear buggy
- [ ] All the new screens are reachable through in-app navigation
```