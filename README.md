# FieldDays
Repository for the Field Days Spec Kit Demo

## Set up
Install from the GitHub repository

uv tool install specify-cli --from git+https://github.com/github/spec-kit.git

## Create the project
Initialized the project and sets up a branch in your working folder.

specify init <project-name>

## Create the constitution
Create or update project governing principles and development guidelines

**/speckit.constitution** Create principles focused on code quality, testing standards, user experience consistency, and performance requirements

## Create the project specification
Create the specification to describe what the application will do. Focus aon what and why, not how.

**/speckit.specify** Build an application that plays a computer versus user game of dice. The user should get the first roll by pressing the enter key. The program should generate two random numbers to represent the roll of the user's dice. The program should then evaluate the users roll against the rules of dice and tell the user whether or not they had a good roll. The program should then roll the dice on behalf of the computer and then display a message praising the user if they won, or expressing sympathy if they lost to the computer. The user can then choose to play again or quit in response to a prompt. Repeat the game or quit based on the user's response.

## Create the implementation plan
Use the /speckit.plan command to provide your tech stack and architecture choices.

**/speckit.plan** Use the C# programming language to build a simple console application. 

## Devide the plan into executable tasks

**/speckit.tasks**

## Implement the specification
Use **/speckit.implement** to create the final result

**/speckit.implement**
