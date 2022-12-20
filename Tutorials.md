Contents

- [GitHub](https://github.com/RastonLab/.github/wiki/Tutorials#github-tutorials)

  - [How to fork a repository](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-fork-a-repository)
  - [How to clone a forked repository](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-clone-a-forked-repository)
  - [How to configure a remote fork](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-configure-a-remote-fork)
  - [How to sync a for with it's upstream](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-sync-a-fork-with-its-upstream-parent)
  - [How to create a pull request to send changes upstream](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-create-a-pull-request-to-send-changes-upstream)

- [React](https://github.com/RastonLab/.github/wiki/Tutorials#react-tutorials)

  - [How to setup a Unix/Linux environment for React applications](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-setup-a-unixlinux-environment-for-react-applications)
  - [How to create a React application](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-create-a-react-application)
  - [How to update a React applications' dependencies](https://github.com/RastonLab/.github/wiki/Tutorials#updating-a-react-applications-dependencies)
  - [How to setup a GitHub Action to host a React application on GitHub Pages](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-setup-a-github-action-to-host-a-react-application-on-github-pages)

- [HTML/CSS/JS](https://github.com/RastonLab/.github/wiki/Tutorials#htmlcssjs-tutorials)
  - [How to setup GitHub Pages for a regular webpage](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-setup-github-pages-for-a-regular-webpage)

---

# GitHub Tutorials

## [How to fork a repository](https://docs.github.com/en/get-started/quickstart/fork-a-repo#forking-a-repository)

We want to fork repositories to have our own copy of a codebase that we can edit. These changes can then be presented upstream (to the parent) and be implemented in a final product.

1. We need to visit the repository we want to fork in the web browser. Near the top right corner there is an icon labeled `Fork` with a Y symbol representing a Git Flow Diagram. Select this icon.

![Image of a GitHub repository with the 'Fork' icon circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-fork/how-to-fork-1.png)

2. `Fork` takes us to a page that is similar to a repository creation page. Here the `Repository name` is prefilled with the upstream's name. It is standard to keep the repository name the same. If the upstream contains a description that will be copied as well. Once configured to your liking, select `Create fork`.

![Image of a GitHub fork creation screen with 'Create fork' circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-fork/how-to-fork-2.png)

3. We will be redirected to the newly created repositories page. In the top left corner we can see the name is structured as `User's GitHub username / Repository name`. Below this it will have the upstream's username or organization and the upstream's repository name structured as `Upstream user or organizations username / upstream repository name`.

![Image of a GitHub repository with the upstream's username and repository name](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-fork/how-to-fork-3.png)

---

## [How to clone a forked repository](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/adding-and-cloning-repositories/cloning-and-forking-repositories-from-github-desktop)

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

---

## [How to configure a remote fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/configuring-a-remote-for-a-fork)

For our use case, we want to edit our fork and then send the changes upstream (to the parent repository). A linking process is needed in certain scenarios (when cloning a fork using WSL). The GitHub desktop application will prompt the user `How are you planning to use this fork?` while cloning. The selection of `To contribute to the parent project` will do the following automatically.

1. Travel to the locally cloned repository in your terminal and run `git remote -v`. Two records should appears starting with `origin` followed by the URL of your forked repository.

![Image of a terminal running the command 'git remote -v'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-configure-remote-fork/how-to-configure-remote-fork-1.png)

2. Run `git remote add upstream upstream-repository-url`. `upstream-repository-url` being the URL of the upstream repository's URL.

![Image of a terminal running the command 'git remote add upstream upstream-repository-url'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-configure-remote-fork/how-to-configure-remote-fork-2.png)

3. Run `git remote -v` again. Below the two `origin` lines there will be two new lines both starting with `upstream` followed by the upstream's repository URL.

![Image of a terminal running the command 'git remote -v'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-configure-remote-fork/how-to-configure-remote-fork-3.png)

---

## [How to sync a fork with its upstream (parent)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)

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

---

## [How to create a pull request to send changes upstream](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)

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

# React Tutorials

## How to setup a Unix/Linux environment for React applications

When installing [Node.js](https://nodejs.org/en/), it is recommended to also install a Node version manager (`nvm`). `nvm` allows developers to quickly and easily install different versions of node via the command line. [Here is the official nvm installation script.](https://github.com/nvm-sh/nvm#install--update-script)

Check the previous link for the most up-to-date command. As of writing, this is the current installation command:

```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.2/install.sh | bash
```

After installation, restart your terminal instance. Next, we need to install the latest version of Node.js and verify the installation succeeded:

```
nvm install node
node --version
```

### Other resources used

- [All Over the Web](https://allover.twodee.org/)
  - This online textbook was written by [Dr. Chris Johnson](https://www.jmu.edu/cise/people/faculty/johnson-chris.shtml) of the [James Madison University Department of Computer Science](https://www.jmu.edu/cise/cs/index.shtml).
  - This textbook was used for his section of CS 347 - Web Development. The portion used for this guide is from the first section of Chapter 10, [Browserless JavaScript](https://allover.twodee.org/server-side-scripting/browserless-javascript/).

---

## [How to create a React Application](https://reactjs.org/docs/create-a-new-react-app.html)

1. Using a terminal, traverse to a directory where you want to create the new React App's directory.

2. Run `npx create-react-app app-name`. `app-name` will be the name of the created React App. The process may take a few minutes. The script will look similar to the image below.

![VSCode Terminal displaying the creation of a new React App](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-app/how-to-create-react-app-1.png)

3. To start the React App locally, run `npm run start` or `npm start`. Both achieve the same goal.

![VSCode Terminal displaying the first part of the run sequence](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-app/how-to-create-react-app-2.png)

The terminal will then refresh to show (if there are errors or warnings they will appear here):

![VSCode Terminal displaying the second part of the run sequence](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-app/how-to-create-react-app-3.png)

4. A web browser should automatically open (if not, the default address is `http://localhost:3000/`) to display the application.

![A web browser displaying the initial React App template running locally](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-app/how-to-create-react-app-4.png)

---

## Updating a React Applications' Dependencies

Over time,dependencies are updated with new features, increased stability, and security updates. To check which dependencies are outdated, run the following command:

```
npm outdated
```

A result with outdated dependencies will look like:

```
Package           Current   Wanted   Latest  Location                       Depended by
@emotion/react    11.10.4  11.10.5  11.10.5  node_modules/@emotion/react    Virtual-FTIR-Spectrometer
@emotion/styled   11.10.4  11.10.5  11.10.5  node_modules/@emotion/styled   Virtual-FTIR-Spectrometer
@mui/material      5.10.7   5.11.1   5.11.1  node_modules/@mui/material     Virtual-FTIR-Spectrometer
@sentry/react      7.14.0   7.28.0   7.28.0  node_modules/@sentry/react     Virtual-FTIR-Spectrometer
@sentry/tracing    7.14.0   7.28.0   7.28.0  node_modules/@sentry/tracing   Virtual-FTIR-Spectrometer
react-redux         8.0.4    8.0.5    8.0.5  node_modules/react-redux       Virtual-FTIR-Spectrometer
react-router-dom    6.4.1    6.5.0    6.5.0  node_modules/react-router-dom  Virtual-FTIR-Spectrometer
react-to-print     2.14.7  2.14.10  2.14.10  node_modules/react-to-print    Virtual-FTIR-Spectrometer
redux-thunk         2.4.1    2.4.2    2.4.2  node_modules/redux-thunk       Virtual-FTIR-Spectrometer
```

If nothing needs to be updated, the command will return nothing. To update these dependencies, run the following command:

```
npx npm-check-updates -u
```

This command will update the `package.json` file with the latest version. A result that successfully updates `package.json` will look like:

```
[====================] 16/16 100%

 @emotion/react    ^11.10.4  →  ^11.10.5
 @emotion/styled   ^11.10.4  →  ^11.10.5
 @mui/material      ^5.10.7  →   ^5.11.1
 @sentry/react      ^7.14.0  →   ^7.28.0
 @sentry/tracing    ^7.14.0  →   ^7.28.0
 react-redux         ^8.0.4  →    ^8.0.5
 react-router-dom    ^6.4.1  →    ^6.5.0
 react-to-print     ^2.14.7  →  ^2.14.10
 redux-thunk         ^2.4.1  →    ^2.4.2

Run npm install to install new versions.
```

After updating `package.json`, run the following command to install the new versions:

```
npm install
```

---

## [How to setup a GitHub Action to host a React Application on GitHub Pages]()

When working in a team, having working examples and demonstrations allows code reviews and sharing to be more efficient. Below we will use a GitHub Action to automatically build a React Application and host on GitHub Pages. The action we will be using is from [JamesIves](https://github.com/JamesIves/github-pages-deploy-action#getting-started-airplane).

1. Traverse to the React App repository you want hosted on GitHub Pages.

2. Create a directory called `.github`.

![VSCode instance with a newly created directory named '.github'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-1.png)

In this directory, create another called `workflows`

![VSCode instance with a newly created directory named 'workflows'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-2.png)

3. In the `workflows` directory, create a file called `deploy.yml`.

![VSCode instance with a newly created file named 'deploy.yml'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-3.png)

4. In `deploy.yml`, put the following:

```
name: Build and Deploy
on: [push]
permissions:
  contents: write
jobs:
  build-and-deploy:
    concurrency: ci-${{ github.ref }} # Recommended if you intend to make multiple deployments in quick succession.
    runs-on: ubuntu-latest
    steps:
      - name: Checkout 🛎️
        uses: actions/checkout@v3

      - name: Install and Build 🔧 # This example project is built using npm and outputs the result to the 'build' folder. Replace with the commands required to build your project, or remove this step entirely if your site is pre-built.
        run: |
          npm ci
          npm run build

      - name: Deploy 🚀
        uses: JamesIves/github-pages-deploy-action@v4.3.3
        with:
          branch: gh-pages # The branch the action should deploy to.
          folder: build # The folder the action should deploy.
```

If the React App is throws any warnings during compilation, the file above will fail. Under `Install and Build 🔧`, replace `npm run build` with `CI=false npm run build`. This ignores warnings and will allow the script to progress.

5. Commit and push these changes to the GitHub repository.

6. Visit the repository using a web browser. To the left of the number of commits will be either an orange dot, a red X, or a green checkmark. The orange dot means the GitHub Action is still running. A red X means the Action failed. A green checkmark means the action succeeded.

![GitHub repository where the GitHub Action status is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-4.png)

Any of these icons can be clicked on to bring up a small window with some information about the Action.

![GitHub repository where the GitHub Action status is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-5.png)

In this small window there is a link titled `details` that when pressed will direct you to the "shell" that is running the commands from the Action. Here you will receive a terminal-like experience where the automation can be viewed. If an error occurs, you can check here for where the Action failed and what error was given.

![GitHub repository where the GitHub Action summary is displayed](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-6.png)

7. When the Action is successful, go to the repository's `Settings` tab and select `Pages`.

![GitHub repository where the settings and pages tabs are circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-7.png)

8. Under `Source`, select the dropdown menu that starts with `None`. Select the branch `gh-pages`.

![GitHub repository where the GitHub Pages source is being changed to 'gh-pages'](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-8.png)

Keep the folder as `/(root)` and press `Save`.

![GitHub repository where the updated GitHub Pages source is being saved](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-9.png)

9. At this point the page is "active" but the file path will be off. Return to an editor and edit the `package.json` file. The `homepage` will differ between repositories. In the `Settings` under `Pages`, there will be a popup titled `Your site is ready to be published at ...` provides a link. This link will be used with `homepage`. Commit and push these changes to the repository.

![VSCode instance where 'package.json' is appended with a 'homepage' attribute](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-10.png)

10. Return to the GitHub repository in a web browser. On the right, under `Environments` there will be a rocket ship icon beside the text `github-pages`. Click on this text.

![GitHub repository with the Environment 'github-pages' circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-11.png)

11. This page shows the past GitHub Pages builds on the React App. Here you can select `View Deployment` to easily visit the hosted app.

![GitHub repository showing the github-pages deployment history. 'View deployment' is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-12.png)

![A web browser running the newly hosted React App from the repository](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-react-ghpages-action/how-to-create-react-ghpages-action-13.png)

# HTML/CSS/JS Tutorials

## [How to setup GitHub Pages for a regular webpage](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

When working in a team, having working examples and demonstrations allows code reviews and sharing to be more efficient. Below we will use GitHub Pages to host a webpage from a GitHub repository. This webpage will automatically update as commits are pushed (as long as the correct branch is selected).

1. Before starting, ready a repository with the changes and files you want hosted.

2. In a web browser, go to the repository's `Settings` and select the `Pages` tab.

![Image of a GitHub repository in browser with 'Settings' and 'Pages' circled.](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-ghpages-webpage/how-to-create-ghpages-webpage-1.png)

3. Select the `Source` (branch) you want the webpage to use. Typically this will be the `main` branch.

![Image of a GitHub repository in browser looking at the GitHub Pages settings. Here the `Source` dropdown is selected with `main` circled.](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-ghpages-webpage/how-to-create-ghpages-webpage-2.png)

4. Once the `Source` is selected, the changes can be saved.

![Image of a GitHub repository in browser looking at the GitHub Pages settings. Here the 'Save' icon is circled.](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-ghpages-webpage/how-to-create-ghpages-webpage-3.png)

5. Once saved, the page will refresh. The hosted websites URL will be presented to you.

![Image of a GitHub repository in browser looking at the GitHub Pages settings. Here the hosted URL is circled.](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-ghpages-webpage/how-to-create-ghpages-webpage-4.png)

6. However, the website may no be ready yet. An automated process performed by GitHub will start the hosting process. Visit the `Code` page in the repository using a web browser (typically the default view). To the left of the number of commits will be either an orange dot, a red X, or a green checkmark. The orange dot means the setup is still running. A red X means the setup failed. A green checkmark means the setup succeeded.

![Image of a GitHub repository in browser where the GitHub Action status is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-ghpages-webpage/how-to-create-ghpages-webpage-5.png)

7. Once the setup process is successful and completed, a checkmark will show to the left of the number of commits. Clicking this checkmark will breakdown different steps the setup went through. On the right hand side, under `Environments`, `github-pages` will say `Active`.

![Image of a GitHub repository in browser where the GitHub Action status and 'Environment' status is circled](https://raw.githubusercontent.com/RastonLab/.github/main/wiki-images/how-to-create-ghpages-webpage/how-to-create-ghpages-webpage-6.png)
