# [How to create a pull request to send changes upstream](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)

Progress does not occur if the changes are not sent to the central project repository. The following will show you how to send additions and changes from your fork upstream to the parent repository. The following assumes additions and changes are pushed and ready on your fork.

1. Looking at your fork on GitHub, it will say `This branch is X commit(s) ahead...`. `X` being the number of commits that the fork is behind.

![Image of a GitHub repository fork with the number of commits ahead upstream circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-pull-request/how-to-create-pull-request-1.png)

2. On the same page, select `Contribute` and then `Open pull request`.

![Image of a GitHub repository with 'Contribute' and 'Open pull request' circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-pull-request/how-to-create-pull-request-2.png)

3. This page presents many pieces of useful information. The base repository is the repository upstream. The head is your fork. The number of commits and files changed is displayed too. At the bottom a diff of the changes is presented so you can review and make sure the correct changes are present.

![Image of a GitHub repository where 'Create pull request' is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-pull-request/how-to-create-pull-request-3.png)

4. The following page allows the user to name the pull request and leave comments. Once filled out select `Create pull request`. It is possible to use keywords to automatically close issues when a pull request is accepted. That list of keywords can be found [here](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue).

![Image of a GitHub repository where 'Create pull request' is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-pull-request/how-to-create-pull-request-4.png)

![Image of a GitHub repository where 'Create pull request' and a comment is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-pull-request/how-to-create-pull-request-5.png)

5. If an issue was associated with the pull request using a keyword, a comment will generate on the issue linking to the pull request.

![Image of a GitHub repository issue where a linked pull request is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-pull-request/how-to-create-pull-request-6.png)

Now the following pull request will need to be reviewed and merged by a project lead or reviewed by a certain threshold of people before a merge is allowed.
