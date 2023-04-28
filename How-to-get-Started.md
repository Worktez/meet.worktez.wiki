# Prequisites:
Before getting started you should be able to run [Worktez/worktez](https://github.com/Worktez/worktez) locally.


## How to clone:   
1. Fork the [meet.worktez](https://github.com/Worktez/meet.worktez) repository.
2. Clone your fork: `git clone <your forked repository>`
3. Add Upstream: `git remote add upstream  <Original Repository>`
4. Check the upstream: `git remote -v`   

## How to run the Project:
1. Run `ng serve` in `meet.worktez` project to start up the UI.
2. Run `firebase emulators:start` in `worktez/worktez` project.

## How to contribute:
1. Pull the changes from upstream: `git pull upstream dev-angular`
2. Create a branch: `git branch <your branch name>`
3. Check out your branch: `git checkout <your branch name>`
4. Make changes and commit them: `git commit -a`
5. Push your changes:  `git push --set-upstream origin <your branch name>`
6. Create a pull request to the `dev-angular` branch.

## Working Branch Naming conventions:
Main Branch should be Given as `Feat` or `Fix` to define it as a Feature or Fix, respectively.

Main Branch should be a sub-branch of the Master.

The SubBranch should describe the Component you are working on.

Eg: `Fix/Dashboard`
    `Feat/Meets`

## Commit Message Conventions:
The commit message should be limited to **72 characters**.

The _First Part_ of the commit message should contain the _Brach name_ you are working on.

The _second Part_ of the commit message should give a _brief of the changes_ done.

Eg: `Fix(Dashboard): Improved Labels with Lazy loading`