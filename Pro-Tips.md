# Pro Tips
It's not necessary that you follow them but these can be REALLY useful.

## Install NPM
**Npm** stands for Node Package Manager. Basically you it's like a repository of useful programs for web development like servers, transpilers, compilers, etc. You can use Npm in the same way a `apt-get` (Linux) or `brew` (Mac). You install it by installing Node from this site: [https://nodejs.org/en/](https://nodejs.org/en/)

Let's see an example:  
`npm install -g less`  

Here we intalled **Less** globally (-g). This means we can use it anywhere, like this:  
`lessc styles.less`  

On the other hand, we can install it locally (without the `-g` option), for a specific project. In this case the `lessc` command will only be available if you are inside your project's root folder, or any other folder contained within it.  

**Note:** if you want to install packages locally, you must first initialize a Node project with `npm init`

## Install Bower 
**Bower** is another package manager which you can use to import resources for your project like **Bootstrap** and **jQuery**. It works in the same way as **Npm**. You can install packages locally and globally, but since most of the times you will be importing resources for your project, you will install most of them locally. If you want to take a look, you can do so here: [http://bower.io/](http://bower.io/)

To install Bower you need **Node**, **Npm** and **Git**.  
Once you got those installed, just run:  
`npm install -g bower`

Let's see an example:
`cd /path/to/my/project/root`

Initialize a Bower project  
`bower init`

You can configure each of the options when initializing but it's not necessary. If you want to skip the configuration just "ENTER, ENTER, ENTER, ENTER" until it finishes. You can change these later don't worry :P

