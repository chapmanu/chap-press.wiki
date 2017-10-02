A child theme, Chap-Press, has been created and activated based on the [WordPress Codex](https://codex.wordpress.org/Child_Themes) standards. This child theme is branched of off the default `twenty-seventeen` theme. Updates with the core WordPress files and the parent theme can proceed as normal. The child theme  uses Sass with a custom stylesheet and partial files for modular organization. A `functions.php` is also present to enqueue the necessary stylesheets and incorporating other styling edits.

**Running Sass**

- Navigate to: `/content/themes/chappress`
- On the command line, run: `sass main.scss style.css`
- A newly created `style.css` will be output to the same directory. This is the main file the child theme uses for css.

For editing compontents, navigate to the `sass` folder and edit or add to the list of partials. After the edits, run sass on the command line as shown above.

**File structure**
```
|-- content
    -- chappress
      |-- images
      |-- sass
          |-- (sass partial files)
      |-- functions.php
      |-- main.scss
      |-- style.css
    -- twentyseventeen
      |-- (all files for this default theme)
    -- index.php   
```

**SMC Theme** 

The sass variables for Chapman University's [Web Style Guide](https://chapmanu.github.io/smc-style-guide/) are located at `/sass/_smc_styles.scss`. This file is imported first in the main.scss and can be used throughout the rest of the partial files.


 