# How to setup a Unix/Linux environment for React applications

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

## Other resources used

- [All Over the Web](https://allover.twodee.org/)
  - This online textbook was written by [Dr. Chris Johnson](https://www.jmu.edu/cise/people/faculty/johnson-chris.shtml) of the [James Madison University Department of Computer Science](https://www.jmu.edu/cise/cs/index.shtml).
  - This textbook was used for his section of CS 347 - Web Development. The portion used for this guide is from the first section of Chapter 10, [Browserless JavaScript](https://allover.twodee.org/server-side-scripting/browserless-javascript/).
