Creating a pull request

To contribute code you generate a pull request. A pull request allows the other developers to evaluate the changes you propose to do to the code. This page details how to create a valid pull request.

First of all, it is assumed that you have been following the directions on [this page](https://github.com/hollie/misterhouse/wiki/Contributing#developing-using-git) to add your modifications. Steps you should not miss are: 
 * clone the original hollie/misterhouse repo to your own github account.
 * checkout the 'master' branch as this is [the branch on which development is taking place](https://github.com/hollie/misterhouse/wiki/Release-process-of-a-new-stable-release).
 * create a new branch (which is called a feature branch) from master where you make your changes in. Pick a short but descriptive name. Creating this feature branch is important as it is required for you to be able to create a pull request specifically for the change you want to apply.
 * commit the feature branch to your github repo.
 
Now you're ready to create the pull request through the web interface of github:
 * Navigate to the feature branch in your repo and click the 'generate pull request button.
 ![Generate pull request](images/New-pull-01.png)
 * By default the pull request will be generated against the 'stable' branch of hollie/misterhouse. This is not the correct branch as we're developing on 'master'. Edit the pull request accordingly.
 ![Edit the pull request](images/New-pull-02.png)
 and
 ![Select the master branch](images/New-pull-03.png)
 * Add context to your pull request (if it is not already generated from the commit message you added, you can do that by using the [well-formatted commit messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)) and generate the pull request.
 ![Select the master branch](images/New-pull-04.png)
 
 Optionally, notify the mailing list to ensure everybody knows an incoming pull request is available for testing.

More info on [using pull requests](https://help.github.com/articles/using-pull-requests) from github is also an interesting read.
 