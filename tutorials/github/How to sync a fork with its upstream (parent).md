# [How to sync a fork with its upstream (parent)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)

Once changes are made upstream (to the parent repository) your personal fork will need to be updated to match.

1. Looking at your fork on GitHub, it will say `This branch is X commit(s) behind...`. `X` being the number of commits that the fork is behind.

![Image of a GitHub repository fork with the number of commits behind upstream circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-sync-fork/how-to-sync-fork-1.png)

2. On the same page, select `Fetch upstream` and then `Fetch and merge`.

![Image of a GitHub repository with 'Fetch upstream' and 'Fetch and merge' circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-sync-fork/how-to-sync-fork-2.png)

3. This automatically fetches and merges the latest version to your GitHub repository.

![Image of a GitHub repository with a success message from an upstream merge circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-sync-fork/how-to-sync-fork-3.png)

4.

- **IF USING GITHUB DESKTOP.**
  - On GitHub Desktop, the application should automatically update and prompt you to `Pull origin` to update the local codebase.

![Image of a GitHub Desktop application with 'Pull origin' circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-sync-fork/how-to-sync-fork-4.png)

- **IF USING WSL**
  - In VSCode, open a terminal where the working directory is the local repository. Run `git fetch upstream`.

![Image of a terminal running 'git fetch upstream'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-sync-fork/how-to-sync-fork-5.png)

- Now run `git pull`. This updated the local repository to match upstream.

![Image of a terminal running 'git pull'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-sync-fork/how-to-sync-fork-6.png)
