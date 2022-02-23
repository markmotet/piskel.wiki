## Introduction
_(describe the chosen project, what does the system do, where did you find it, why did you select it)_
## Migration to CI
_(describe which changes you had to make to move it to GitHub CI, which challenges did you encounter and how did you save these challenges.)_
## Explain the CI workflows you have set up.
_npm-grunt_\
This workflow is the build and test workflow for the Piskel app. The build job runs on ubuntu-latest as well as node versions 12, 14, and 16. The build job utilizes the upload-artifact action and the test job requires the build job. The test job runs on ubuntu-latest and windows-2016. The test job uses grunt test. The tests are currently failing due to the Piskel developers not due to the workflow itself.\

_discord_\
This  workflow ...
## CI Change Scenario
_(describe a sample scenario with screen shots that shows the CI workflows at work)_
## Team work log
_(describe a log book of all work that team members performed on this project, including times and tasks performed.)_

| Person | Task                             | Time |
|--------|----------------------------------|------|
|Mark    |Found suitable repo               |1.5h  |
|Mark    |Set up branch protection          |0.5h  |
|Mark    |Create report template            |0.5h  |
|Mark    |Set up Discord workflow           |1h    |
|Joey    |Build / Test workflow             |2h    |
|Joey    |Build locally/ troubleshoot failing tests  |2h    |