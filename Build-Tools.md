# vanilla build

## Overview

> **Notice:** This part of the `vanilla-cli` has non-php dependencies. See [installing node.js and yarn](https://github.com/vanilla/vanilla-cli/wiki/Node.js-Processes) for installation instructions.

Both the core of Vanilla and its many addons often have their own tools to build their frontend dependencies. Normally these tools bundle, concatenate, and/or minify the javascript and styles, compress images and other assets, and may include a CSS authoring tool such as [Sass](http://sass-lang.com/) or [Less](http://lesscss.org/). Many of these build toolchains accomplish the same objective but in different ways.

The build tool aims to provide a consistant experience to building a frontend assets for vanilla (js/css/images). By default it will check your project for an existing build process and attempt to hook into that, but it provides its own mature, well tested build processes as well.

You can choose which build process to use by defining a `buildProcessVersion` in your project's [addon.json](http://docs.vanillaforums.com/developer) file and settings it to a valid build process version. Currently valid versions are `1.0` and `legacy`

### Usage
`vanilla build [<options>]`

### Options

#### `--process [process_version]`
Select the build process you wish to use. This will override any other method of settings the `buildProcessVersion`. See [processes](#build-processes) for information about the different built processes.

#### `--watch`
Run the build process in watch mode. This will listen for changes in your code and recompile the parts that have changed. It spawns a local server meant to hook into the [livereload](http://livereload.com/extensions/) browser extension for [Chrome](https://chrome.google.com/webstore/detail/livereload/jnihajbhpnppcggbcgedagnkighmdlei), [Firefox](https://addons.mozilla.org/en-US/firefox/addon/livereload/), and [Safari](http://livereload.com/extensions/). This is officially supported by the `1.0` build process only. It may also work with the `legacy` build process if the theme supports it.

#### `--verbose`
Log additional output to stdout. This is helpful for finding out what might be wrong in your build process and outlines each step as they occur.

#### `--reset`
This tool has its own javascript dependencies that it relies on to function properly. Some of these are native modules and may require recompilation if your OS or Node.js installation get upgraded. This flags clears all cached modules and reinstall/recompiles them. The tool will attempt to do this automatically if necessary, but this command can be useful for fixing dependency related issues.

## Processes
This tool contains multiple build process. All new projects should use the latest numbered version. 

#### Process Versioning
The build processes use [semantic versioning](http://semver.org/). To summarize:

- **MAJOR** version when you make incompatible API changes,
- **MINOR** version when you add functionality in a backwards-compatible manner, and
- **PATCH** version when you make backwards-compatible bug fixes.


### 1.0

This is the primary build process. It is based on the build tool [gulp](http://gulpjs.com/) It builds stylesheets using [node-sass](https://github.com/sass/node-sass), bundles javascript with [webpack](https://github.com/webpack/webpack) and [babel](https://babeljs.io/), and compresses image assets.

This build process relies on the addon having the following structure for its source files:

> **Note:** Javascript is **not** concatenated in this build process. It is bundled using [ES6 modules](https://hacks.mozilla.org/2015/08/es6-in-depth-modules/) and a module bundler. This means that all javascript that you use must be explicitly imported. This means using [npm modules](http://npmjs.com) and not [bower](https://bower.io/). [Bower is deprecated](https://github.com/bower/bower/issues/2298) and the creators recommend using webpack and yarn instead.

```
addonfoldername
|--src
   |--js
      |--entry.js
      |--another-file.js
   |--scss
      |--some-entry-file.scss
      |--_not-an-entry-file.scss
   |--images
      |--some-image.jpg
      |--another-image.png
      |--vector-format.svg
      |--folder
         |--some-file.gif
```

### Legacy
> __Notice__: This build process is deprecated and only exists to support legacy addons. New projects should use the latest numbered build process.

> __Notice__: This process requires you to install a projects dependencies in its own folder before it is run. Install them with `yarn install` before proceding. 

**This build process is not a magic bullet. It will not fix a broken legacy build process. It is only a wrapper around an existing one.**

This build process will attempt to find the tasks `build` and `watch` tasks by:
1. Checking if any `npm scripts` exists named `build` or `watch` and running those.
2. Then checking and running any of the following if they exist. You can have multiple of these
- `gulp default`, `gulp build`, or `gulp watch` tasks.
- `grunt default`, `grunt build`, or `grunt watch` tasks
- If a Gemfile exists, try to build ruby-sass with [Compass](https://github.com/Compass/compass) using `compass compile` or `compass watch`

This legacy build process will also create an empty `bower_components` if a `bower.json` file exists and the folder does not. This is to prevent certain build process from crashing even if you have no bower components.

This process will **not** install your `node_modules` or `bower_components` for you. You are responsible for those yourself and they can normally be handled by running `yarn install`.

If there are major issues with a legacy build process consider converting it to one of the new built in ones.
