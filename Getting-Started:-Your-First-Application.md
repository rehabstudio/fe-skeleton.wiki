# Initial Setup
Cloning the skeleton is the first step to any build. While cloning be sure to specify whatever folder name is most relevant for you and your project. After cloning you will also need to remove the inner `.git` folder so the skeleton reverts to just being a plain folder again (and isn't pointing at the skeleton github repository any more). This will allow you to re-initialise git and point the folder at any repository you please. See the code below:

```
git clone git@github.com:rehabstudio/fe-skeleton.git my-first-application;
cd ./my-first-application && rm -rf ./.git
```

Now that you've cloned the skeleton and disassociated it with the remote repository you're ready to get node dependencies in place. The build chain that the skeleton offers is powered by various node packages which you'll need to have before attempting to use any of the skeletons functionality. Ensure you have the required node packages by running the following command:

```
npm install;
```

The NPM installation of packages will take a varying amount of time (dependant on version of NPM and also connection speed). Once the packages have been downloaded, you're ready to start building your first application!


# HTML
Markup is the foundation of any front-end project and the skeleton gives you the ability to write HTML and have it served in the distributable folder (`dist/`).

Add the following markup into `html/index.html`:

```
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8" />
        <title>My First Application</title>
        <link href="/css/main.css" rel="stylesheet" />
    </head>
    <body>
        <button class="js-test-button">Click Me</button>
        <script src="/js/main.js"></script>
    </body>
</html>
```

With this source file created lets get it copied into our `dist/` folder for serving. Run the following command to do so:

```
gulp html;
```

In your project folder a newly created `dist/` folder should have appeared with an `index.html` contained within it. To serve your static files simply run the webserver via gulp with the following command:

```
gulp server;
```

The gulp task should automatically open a tab in your browser and navigate to a localhost URL and port that's being used to serve the `dist/` folder, but if it hasn't, examine the terminal output where you should see the URL to use.

# CSS
The skeleton has a gulp task to compile SCSS into CSS. Let's start by having a stylesheet. Place the following code into `css/src/main.scss`:

```
html,
body {
    background: #CCC;
}
```

Now we need to make the skeleton aware that the stylesheet is there and needs compiled. Open `run/config.js` and find the `taskConfiguration.styles.bundles` array. Add the following into the array:

```
{ sourceFilePath: './css/src/main.scss', outputFileName: 'main' }
```

With the source file in place and the skeleton aware of the desired bundle, let's trigger the build:

```gulp styles;```

This will have compiled the styles and placed them into the `dist/` folder. If you refresh the page in your browser you should see CSS styles taking effect.

# JS
JavaScript functionality is bundled and minified via Webpack. Let's add some interaction to the page. Create `js/src/main.js` and add the following to it:

```
setTimeout(() => {
    console.info('Test log within an ES2015 arrow function.');
}, 0);

document.querySelector('.js-test-button').addEventListener('click', function() {
    alert('Hello World.');
}, false);
```

With source code in place we need to tell the skeleton where it is. Open the skeletons config file (`run/config.js`) and look for `taskConfiguration.scripts.webpackSettings`. This is where we'll inform webpack of the bundle needing built. Add the following to the `entry` object:

```
   main: './js/src/main.js'
```

All that's left is to make the build tools compile the JS. You can do so with the following command:

```
gulp scripts;
```

Refresh the page in your browser again and you should be able to see the console logging as well as have some click interaction on the button. Congratulations; you've now compiled and served your own HTML, CSS and JS!