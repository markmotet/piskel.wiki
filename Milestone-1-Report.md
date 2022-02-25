## Introduction
For this Milestone, we opted to implement continuous integration and continuous delivery on Piskel; a JavaScript-based online editor platform for animated sprites & pixel art. Mark found this project in GitHub search while looking for a medium-scope project that had some sort of unit tests that we could utilize. Piskel seemed like the perfect project to work on since it already had unit tests and a build script (Node.js) in place, but was missing the CI component which is exactly what we needed.
## Migration to CI
Since unit tests and a build script already existed in Piskel, the main bulk of our work was to correctly setup GitHub Actions to create a workflow that automatically builds and runs the existing unit tests, along with another workflow later on that sends a message to our discord server when a git push is done to the master branch, or when an issue is created. We did so by setting up the appropriate .yml files under .github/workflows for each workflow. The biggest challenge we encountered was that, after setting up the workflow for unit testing, some tests were failing:

![](https://github.com/markmotet/piskel/blob/master/wiki_images/figure1-failing_tests.PNG)

After some investigating, we were able to confirm that the failing tests were in the master branch that we forked the project from:

![](https://github.com/markmotet/piskel/blob/master/wiki_images/figure2_Issue_in_original_repo.png)

So it wasn't an issue in our workflow.

## Explain the CI workflows you have set up.
_npm-grunt_\
This workflow is the build and test workflow for the Piskel app. The build job runs on ubuntu-latest as well as node versions 12, 14, and 16. The build job utilizes the upload-artifact action and the test job requires the build job. The test job runs on ubuntu-latest and windows-2016. The test job uses grunt test. The tests are currently failing due to the Piskel developers not due to the workflow itself.\

_discord_\
This workflow automatically sends a message to our group's Discord server whenever somebody pushes to the repo or opens an issue. It runs on ubuntu-latest and uses appleboy's discord-action@master community action. The action uses a webhook id and token stored in our repo's secrets to securely access our Discord server. Here's a sample of the kind of messages this workflow sends to our Discord server:

![Screenshot 2022-02-24 173532](https://user-images.githubusercontent.com/47171417/155636878-67f83f96-e4f3-4643-bbe1-185b449b3bb0.png)

## CI Change Scenario
As an example scenario, Mark uploads and pushes an image to the repo on the CI-demonstration branch.

![A](https://user-images.githubusercontent.com/47171417/155638877-c81330fe-6ce5-4784-91ad-3093f7a1c789.png)

Next, our Discord workflow automatically triggers from the push event, and sends us a message in our Discord server.

![E](https://user-images.githubusercontent.com/47171417/155639008-3406d956-26a1-4844-8e99-2a83a8546452.png)

Mark then submits a pull request to merge Ci-demonstration to the main branch.

![B](https://user-images.githubusercontent.com/47171417/155639061-47b4e1fb-18e8-44f9-9511-009b361f1f6c.png)

The pull request triggers the npm-grunt workflow and automatically builds the app and runs the unit tests.

![D](https://user-images.githubusercontent.com/47171417/155639178-eb762a34-2778-48a4-af34-71fa43c7b5d6.png)

Because of the main branch protection we set up, another collaborator must review the pull request before merging the code. Ideally we would prevent merging the pull request until all the tests pass, but the repo we forked failed the tests from the start.

Once reviewed and approved, we are confident that the new code works and are automatically notified about the changes thanks to our CI set up.

## Team work log

| Person | Task                             | Time |
|--------|----------------------------------|------|
|Mark    |Found suitable repo               |1.5h  |
|Mark    |Set up branch protection          |0.5h  |
|Mark    |Create report template            |0.5h  |
|Mark    |Set up Discord workflow           |1h    |
|Mark    |Document Discord workflow         |0.5h  |
|Mark    |Finished CI change scenario on the wiki |1h  |
|Joey    |Build / Test workflow             |2h    |
|Joey    |Build locally/ troubleshoot failing tests  |2h    |
|Mostafa |Set up npm-grunt.yml |1h    |
|Mostafa |Test GitHub Projects for tracking |0.5h    |
|Mostafa |"Introduction" and Migration to CI" in wiki |1h    |
|Mostafa |Set up logic for wiki images|0.5h    |
