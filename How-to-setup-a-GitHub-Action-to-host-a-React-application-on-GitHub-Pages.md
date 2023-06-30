# How to setup a GitHub Action to host a React Application on GitHub Pages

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

---

**NOTE**

If using the default GitHub Pages domain (`username.github.io`)
- `package.json`
  - `homepage` should be set to: `https://username.github.io/repository-name`
- `public/404.html`
  - `pathSegmentsToKeep` should be set to: `1`
- `src/index.js`
  - If using React Router, the BrowerRouter `basename` should be set to: `/repository-name`

If using a custom domain:
- `package.json`
  - `homepage` should be set to that domain.
- `public/404.html`
  - `pathSegmentsToKeep` should be set to: `0`
- `src/index.js`
  - If using React Router, the BrowerRouter `basename` should be set to: `/`