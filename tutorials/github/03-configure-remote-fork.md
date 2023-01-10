# [How to configure a remote fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/configuring-a-remote-for-a-fork)

For our use case, we want to edit our fork and then send the changes upstream (to the parent repository). A linking process is needed in certain scenarios (when cloning a fork using WSL). The GitHub desktop application will prompt the user `How are you planning to use this fork?` while cloning. The selection of `To contribute to the parent project` will do the following automatically.

1. Travel to the locally cloned repository in your terminal and run `git remote -v`. Two records should appears starting with `origin` followed by the URL of your forked repository.

![Image of a terminal running the command 'git remote -v'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-configure-remote-fork/how-to-configure-remote-fork-1.png)

2. Run `git remote add upstream upstream-repository-url`. `upstream-repository-url` being the URL of the upstream repository's URL.

![Image of a terminal running the command 'git remote add upstream upstream-repository-url'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-configure-remote-fork/how-to-configure-remote-fork-2.png)

3. Run `git remote -v` again. Below the two `origin` lines there will be two new lines both starting with `upstream` followed by the upstream's repository URL.

![Image of a terminal running the command 'git remote -v'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-configure-remote-fork/how-to-configure-remote-fork-3.png)
