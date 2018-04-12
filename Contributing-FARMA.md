# Contributing FARMA

### Fork
First perform the fork of the [repository](https://github.com/dmarczal/FARMA)
 

### Get your fork
Access your profile https://github.com/YourUser
Find repository FARMA

### Clone it

Run `git clone https://github.com/YourUser/FARMA.git`

### Enter directory

`cd FARMA`

### Point to original repository

`git remote add upstream https://github.com/dmarczal/FARMA.git`

Now we have two repositories on disk:
1. o _**origin**_, which points to your project fork on GitHub. You have read and write access on this remote.
2. o _**upstream**_, which points to the main project repository in GitHub. You only have read access on this remote.

## Developing your contribution

1. Go to the master branch

 Run `git checkout master`

2. Update the two repositories

 Run `git pull upstream master && git push origin master`

3. Create your branch to develop your contributions, define a name that reminds you of what you are developing. 

 Run `git checkout -b name-your-branch`

4.  Run the test and ensure that all test are green. We just accpeted functionaly, bug fix, etc. with its respective test.

 Run `Bundle exec rspec`

## Creating Pull Request

After finishing developing you need to submit a request for your contribution to be added to the main repository, for this we use the pull request.

First add your changes

 Run `git add .`

First commit your changes, put a message to define what was done

 Run `git commit -m "Your message"`

Send your changes

 Run `git pull upstream master && git push -u origin name-your-branch`

The command creates a branch in your project / fork in GitHub. The -u flag binds this branch to its remote; so in the future, you can simply type git push origin.

Go back to the browser and access your project's fork (https://github.com/YourUser/FARMA) and you'll see that your new branch is listed at the top with a convenient "Compare & pull request"

After clicking on "Compare & pull request" you can send a comment about your pull request

If this is done, wait until the administrator of the source repository accepts or refuses, if you refuse to remember to always get the messages that will come along with the refusal, they will always be present in the reasons for the refusal.
