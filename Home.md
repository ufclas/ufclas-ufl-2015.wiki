UFCLAS UFL 2015 Documentation
=============================

Guide for Users
----------------
- [User Tutorials](https://it.clas.ufl.edu/kb/category/ufl-2015-theme/)

Notes for Developers
--------------------

### Updates
This theme is still under development, so updates and bug fixes still happen regularly. To receive notice of updates, [watch](https://help.github.com/articles/watching-repositories/) this repository and use a plugin like [WP Pusher](https://wppusher.com/) to get the latest changes from GitHub's master branch.

If you plan on making your own customizations, [fork this repository](https://help.github.com/articles/fork-a-repo/) to make it easier to grab any relevant changes. This hasn't been tested as a parent theme.

### Using Grunt
To edit the CSS, you'll need to use SASS. The template includes files to process the CSS files and minify the JavaScript using a Node.js package called [Grunt](https://gruntjs.com/getting-started). For a detailed tutorial, see [WordPress: Developing with Sass and Grunt.js](https://www.lynda.com/Grunt-js-tutorials/WordPress-Developing-Sass-Grunt-js/372540-2.html).

If you don't want to install Node or use other command-line SASS tools, try alternatives like [Koala](http://koala-app.com/).

### SVG logo
You must allow SVG uploads in WordPress. The SVG logo must be formatted so that it can be used for both the desktop and mobile views. 

Tip: Optimize your SVG's file size first using [SVGOMG](https://jakearchibald.github.io/svgomg/).

Open the SVG file in a text editor. 

- Add xml and doctype tags so that the files are served with correct content type on server
- Add id="Layer_1" to the `<svg>` tag so that the graphic will display.
- Remove the width and height attributes from the `<svg>` so that the graphic will scale as the screen size changes
- Add fill="currentColor" to the `<path>` tags so that they will inherit the color from the CSS `color` property of the parent.
- Add fill="#XXXXXX" for any `<path>` tags that should not be changed by the CSS.
- Remove any style tags, etc.

The final SVG file should look like this:

```HTML
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
<svg id="Layer_1" ...>
  <g>
    <path id="Unit_Text" fill="currentColor" ... />
    <path id="Parent_Unit_Text" fill="currentColor" ... />
    <path id="Logo" fill="currentColor" ... />
    <path id="Bar" fill="#f47836" ... />
  </g>
</svg>
```

### Contributing code and Reporting Problems

See the GitHub Issues tab for known bugs and feature requests. Pull requests are welcome.

For questions or to report an issue, contact [CLAS IT](https://it.clas.ufl.edu/forms/request/)