Contents

- [React](https://github.com/RastonLab/.github/wiki/Tutorials#react-tutorials)

  - [How to setup a Unix/Linux environment for React applications](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-setup-a-unixlinux-environment-for-react-applications)
  - [How to create a React application](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-create-a-react-application)
  - [How to update a React applications' dependencies](https://github.com/RastonLab/.github/wiki/Tutorials#updating-a-react-applications-dependencies)
  - [How to setup a GitHub Action to host a React application on GitHub Pages](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-setup-a-github-action-to-host-a-react-application-on-github-pages)

- [HTML/CSS/JS](https://github.com/RastonLab/.github/wiki/Tutorials#htmlcssjs-tutorials)
  - [How to setup GitHub Pages for a regular webpage](https://github.com/RastonLab/.github/wiki/Tutorials#how-to-setup-github-pages-for-a-regular-webpage)

---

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

## How to setup a GitHub Action to host a React Application on GitHub Pages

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
        uses: JamesIves/github-pages-deploy-action@v4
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
