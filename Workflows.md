The weekplanner has several different workflows, which are making sure that everything is running smoothly in the repository. The current workflows are:
# Development workflow
*Verifies that each new component runs properly* \
**When:** \ 
A pull-request is created, and new commits are made to the branch \
**By who:** \
This workflow can be run by anyone, who has access to the repository \
**Description:** \
The workflow starts by setting the environment to testing (TST), thereafter it runs the unit and integration tests to verify that the new component works as expected. When the tests are done it sets the environment back to development (DEV), so the branch is ready to be merged with develop.

# Release workflow
*Verifies that all the components work correctly together* \
**When:** \
A new release branch is created, or when a hotfix is created for a release branch. \
**By who:** \
This workflow can only be run by members of the *Release-Group* in the GIRAF organization. \
**Description:** \
The workflow starts by setting the environment to staging (ST), where it will run the following tests:
- Integration tests
- End-to-end tests
By running these tests it verifies that every component works together as expected. After this it will build and run the application on Android and IOS, and thereby verify that it works on the two targeted platforms. When the application has been verified the environment for the release branch is set to production (PROD).

## End-to-end tests

# Using workflows
