# Pro Tips
It's not necessary that you follow them but these can be REALLY useful.

## Intall NPM
Npm stands for Node Package Manager. Basically you it's like a repository of useful programs for web development like servers, transpilers, compilers, etc. You can use Npm in the same way a apt-get (Linux) or brew (Mac). You install it by installing Node from this site: [https://nodejs.org/en/](https://nodejs.org/en/)

Let's see an example:  
`npm install -g less`  

Here we intalled less globally (-g). This means we can use it anywhere, like this:  
`lessc styles.less`  

On the other hand, we can install it locally (without the `-g` option), for a specific project. In this case the `lessc` command will only be available if you are inside your project's root folder, or any other folder contained within it.