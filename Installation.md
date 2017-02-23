1. Go to where you want your project to be in terminal, and type
    `git clone https://github.com/toolbox-nyc/gulp`
1. Rename `gulp` folder to your project name
1. Go to your project folder on terminal and type
    1. `npm install` (It will take a while)
    1.  Install bower components with `bower install`
1. (Create a new repository)[https://github.com/new] on github
1. copy the `HTTPS:` url, then type:
```
git remote rename origin upstream
git remote add origin (paste HTTPS here)
git push origin master
```
1. Run `gulp` on your project folder, and it will create a server and open in a browser.