# VSCode

The code editor of choice for this project is [Visual Studio Code](https://code.visualstudio.com/), or VSCode. Along with VSCode itself, there are several [extensions](https://code.visualstudio.com/docs/editor/extension-marketplace) that assist with our project workflow.

- Extensions
  - [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
    - This extension allows developers to view and interact with browser-based web technologies locally.
  - [Live Share Extension Pack](https://marketplace.visualstudio.com/items?itemName=MS-vsliveshare.vsliveshare-pack)
    - This extension allows developers to collaborate on code together remotely.
  - [Remote Development](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.vscode-remote-extensionpack)
    - This extension allows for VSCode to open folders on remote machines (STU and WSL) using the SSH protocol.

# Git Bash and GitHub Desktop

Git Bash and Github Desktop will allow you to get code from the repositories, edit it locally, and then push commits to the remote repository. For more information on how these work, check out the [Git Tutorials](https://github.com/RastonLab/.github/wiki/Onboarding#git-tutorials) on the Onboarding page for more info!

Here is [GitHub's tutorial](https://github.com/git-guides/install-git) for downloading Git Bash and GitHub Desktop for Windows, MacOS, and Linux.

## SSH Keys

SSH keys are a very useful security tool. And GitHub has a convenient tutorial for [checking if you have SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys) and [generating new SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent). Make sure you are reading the correct tutorial for your operating system which is listed under the subtitle.

# WSL (for Windows users)

Things will go a lot easier for Windows users if you can work in a Linux environment. WSL will let you do just that!

## Installing WSL

To install WSL, open either Powershell or Command Prompt with Administrative Privileges. Then type `wsl --install` and hit enter. After this command has done its work, you will need to restart your computer. The first time you open up the Linux distribution (which you can do by going back to Powershell or Command Prompt and running the `wsl` command or opening the Ubuntu app), you will need to give it a username and password. After that, you'll be all set up! You may also find it useful to install the [Terminal App](https://apps.microsoft.com/store/detail/windows-terminal/9N0DX20HK701?hl=en-us&gl=US) from the Microsoft Store which allows you to have multiple tabs open in Ubuntu, Powershell, and Command Prompt. Before use, update your Linux Distribution by running the following commands `sudo apt-get update && sudo apt-get upgrade` (assuming you are using Ubuntu with the Apt package manager).

Here's more information on [installing WSL](https://docs.microsoft.com/en-us/windows/wsl/install).

## Using WSL with VSCode

Now you can use a Linux command line on your Windows machine. Great! But unless you want to code in Nano or Vim, you'll need to connect WSL to VSCode. Fortunately, the Remote Development pack makes this very easy. In VSCode, press `f1` to open the Command Palette then search for or select `Remote-WSL: New Window`. This will open a new window using Linux as your environment! From now on, if you need to work in a Linux environment in VSCode, go to the Remote Explorer page on the sidebar and select `WSL Targets` in the dropdown menu at the top. The a list of your WSL Workspaces will pop up and you can select which one you want to work in.

You can find more information about [WSL and VSCode here](https://code.visualstudio.com/docs/remote/wsl).

# Inkscape

Inkscape is an open source vector graphics editor. This program will allow us to create and manipulate SVG files. Install [Inkscape here](https://inkscape.org/release/inkscape-1.2/).

## Raster vs Vector Graphics

Raster graphics are based off a matrix (bitmap) of pixels. As expanded (zoomed or stretched) the fixed number of pixels are expanded, losing detail. Vector graphics use mathematical formulas instead, allowing for the image to never lose resolution.

- [Understanding SVGs](https://nelilly.github.io/svg-zoo/guides/understanding-svgs)
- [Raster vs Vector](https://www.adobe.com/creativecloud/file-types/image/comparison/raster-vs-vector.html)
- [SVG on the Web - A Practical Guide](https://svgontheweb.com/)

## SVG Optimization

Inkscape provides a large and complex file. Others have created optimization tools that can be used to reduce and simplify the final product.

- [SVGOMG](https://jakearchibald.github.io/svgomg/) - This tool has an easy-to-understand user interface that allows for a user to optimize an SVG file.
- This [video](https://www.youtube.com/watch?v=CzIqFcKo6tU) is dated but shows a general overview of the product.

## Inkscape Tutorials

Like any graphics editing software, Inkscape has many icons with little description of what it does. Here are some videos I found that expose me to the Inkscape's tools.

- [InkScape - Tutorial for Beginners in 11 MINUTES!](https://www.youtube.com/watch?v=-_KJZPOYBeA)
- [Inkscape Ultimate Quickstart Guide for Beginners: How to Use Inkscape Course + Tools Tutorials](https://www.youtube.com/watch?v=girjT1RlShM)

Another method of learning the tool I found useful was playing with the tools blind discovering what they do (do this after watching some basic introduction/tutorial reading or videos)

## Assorted Developer Resources and Examples

The following resources have been found throughout different learning materials and may provide value to developers now and in the future. Most of these items can be seen as "cheatsheets" that neatly and compactly relay information that could be forgotten or misunderstood.

## HTML Resources

### Codecademy

- [Elements and Structure](https://www.codecademy.com/learn/paths/learn-html/tracks/learn-html/modules/learn-html-elements/cheatsheet)
- [Tables](https://www.codecademy.com/learn/paths/learn-html/tracks/learn-html/modules/learn-html-tables/cheatsheet)
- [Forms](https://www.codecademy.com/learn/paths/learn-html/tracks/learn-html/modules/learn-html-forms/cheatsheet)
- [Semantic HTML](https://www.codecademy.com/learn/paths/learn-html/tracks/learn-html/modules/learn-semantic-html/cheatsheet)

## CSS Resources

### Codecademy

- [Syntax and Selectors](https://www.codecademy.com/learn/paths/learn-css/tracks/learn-css/modules/syntax-and-selectors/cheatsheet)
- [Visual Rules](https://www.codecademy.com/learn/paths/learn-css/tracks/learn-css/modules/learn-css-selectors-visual-rules/cheatsheet)
- [The Box Model](https://www.codecademy.com/learn/paths/learn-css/tracks/learn-css/modules/learn-css-box-model/cheatsheet)
- [Display and Positioning](https://www.codecademy.com/learn/paths/learn-css/tracks/learn-css/modules/learn-css-display-positioning/cheatsheet)
- [Colors](https://www.codecademy.com/learn/paths/learn-css/tracks/learn-css/modules/learn-css-colors/cheatsheet)
- [Typography](https://www.codecademy.com/learn/paths/learn-css/tracks/learn-css/modules/learn-css-typography/cheatsheet)

## JavaScript Resources

### Codecademy

- [Introduction](https://www.codecademy.com/learn/paths/introduction-to-javascript/tracks/introduction-to-javascript/modules/learn-javascript-introduction/cheatsheet)
- [Conditionals](https://www.codecademy.com/learn/paths/introduction-to-javascript/tracks/introduction-to-javascript/modules/learn-javascript-control-flow/cheatsheet)
- [Functions](https://www.codecademy.com/learn/paths/introduction-to-javascript/tracks/introduction-to-javascript/modules/learn-javascript-functions/cheatsheet)
- [Scope](https://www.codecademy.com/learn/paths/introduction-to-javascript/tracks/introduction-to-javascript/modules/learn-javascript-scope/cheatsheet)
- [Arrays](https://www.codecademy.com/learn/paths/introduction-to-javascript/tracks/introduction-to-javascript/modules/learn-javascript-arrays/cheatsheet)
- [Loops](https://www.codecademy.com/learn/paths/introduction-to-javascript/tracks/introduction-to-javascript/modules/learn-javascript-loops/cheatsheet)
- [Iterators](https://www.codecademy.com/learn/paths/introduction-to-javascript/tracks/introduction-to-javascript/modules/learn-javascript-iterators/cheatsheet)
- [Objects](https://www.codecademy.com/learn/paths/introduction-to-javascript/tracks/introduction-to-javascript/modules/learn-javascript-objects/cheatsheet)

## React Resources

### Codecademy

- [JSX](https://www.codecademy.com/learn/paths/react-101/tracks/react-101/modules/react-101-jsx-u/cheatsheet)
- [React Components](https://www.codecademy.com/learn/paths/react-101/tracks/react-101/modules/learn-react-components/cheatsheet)
- [Components Interacting](https://www.codecademy.com/learn/paths/react-101/tracks/react-101/modules/learn-react-components-interacting/cheatsheet)
- [Lifecycle Methods](https://www.codecademy.com/learn/paths/react-101/tracks/react-101/modules/react-102-lifecycle-methods-u/cheatsheet)
- [Hooks](https://www.codecademy.com/learn/paths/react-101/tracks/react-101/modules/react-hooks-u/cheatsheet)
- [Stateless Components From Stateful Components](https://www.codecademy.com/learn/paths/react-101/tracks/react-101/modules/react-102-stateless-inherit-stateful-u/cheatsheet)
- [Advanced React](https://www.codecademy.com/learn/paths/react-101/tracks/react-101/modules/react-102-advanced-react-u/cheatsheet)
