# [How to setup GitHub Pages for a regular webpage](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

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
