# [How to clone a forked repository](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop)

The following steps will show how to clone a forked repository. The steps will work for both MacOS and Windows. **HOWEVER**, if a Windows user wants to have their clone in WSL, there will be some differences. Those instructions start at step 4.

The following steps can be used by MacOS and Windows (if WSL is **NOT** needed).

1. Open GitHub Desktop. Under `File`, select the option `Clone repository`.

![Image of GitHub Desktop where 'Clone repository' is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-clone-fork/how-to-clone-fork-1.png)

2. Since the repository has already been forked it can be found under `GitHub.com`. The search bar can help find the repository. Select `Clone` once it is found.

![Image of GitHub Desktop where 'Clone' is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-clone-fork/how-to-clone-fork-2.png)

On the same page, the URL tab can be accompanied with the GitHub URL for the forked repository.

![Image of a GitHub repository where 'Code' and a URL are circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-clone-fork/how-to-clone-fork-3.png)

3. The next popup will talk about contributing to the parent project. You want to select `To contribute to the parent project`. This allows you to skip [manually configuring a remote fork](). Select `Continue`.

![Image of GitHub Desktop where 'Continue' is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-clone-fork/how-to-clone-fork-4.png)

Once this step is finished, the repository will be cloned. You can manage adds, commits, pushes, and pulls here. Using VSCode (or your preferred IDE/editor) work can begin!

4. **IF CLONING IN WSL.** Open VSCode and open the VSCode command interface using `Ctrl + Shift + P`. In this menu find the option `Remote-WSL: New WSL Window using Distro`. This will open a new VSCode instance using WSL.

![Image of VSCode where the show all command and command interface are circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-clone-fork/how-to-clone-fork-5.png)

5. The command interface will update to show the available Linux distribution(s) (distro(s)). Select the one you want to be working in.

![Image of VSCode where the command interface is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-clone-fork/how-to-clone-fork-6.png)

6. Using the navigation bar in the top left, select `Terminal` then `New Terminal`.

![Image of VSCode where 'New Terminal' is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-clone-fork/how-to-clone-fork-7.png)

7. In the terminal, run `git clone repository-url` in the directory you want the repository to reside. `repository-url` is the forked repository's URL.

![Image of the VSCode terminal running 'git clone repository-url'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-clone-fork/how-to-clone-fork-8.png)

8. Open the VSCode `Explorer` (`Ctrl + Shift + E` or the icon of the two pieces of paper in the top left. In this menu select `Open Folder`. This will open a dropdown asking for a file path. Enter the file path to the cloned repositories location.

![Image of VSCode where the 'Explorer' menu is selected. 'Open Folder' and the file path selector are circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-clone-fork/how-to-clone-fork-9.png)

9. The `Explorer` will now show the files and/or directories present in the cloned repository. Work can now begin!

![Image of VSCode where the 'Explorer' menu is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-clone-fork/how-to-clone-fork-10.png)
