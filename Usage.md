## Gulp

DTRT WordPress Plugin Bump is written in Node.js and is designed to be called from within a Gulpfile.

This example is from [DTRT WordPress Plugin Boilerplate's gulpfile.js](https://github.com/dotherightthing/wpdtrt-plugin-boilerplate/blob/7bbc3b63a918984068af79173a5a4755f4b7fe62/gulpfile.js#L595-L691):

```
/**
 * @function version
 * @summary Tasks which version the plugin
 * @param {runSequenceCallback} callback - The callback that handles the response
 * @memberOf gulp
 */
gulp.task("version", (callback) => {


    gulp_helper_taskheader(
        "4",
        "Version",
        "Bump",
        ""
    );


    runSequence(
        "version_update",
        "version_replace",
        "version_update_autoload",
        callback
    );
});


/**
 * @function version_update
 * @summary Update the boilerplate dependency to the latest version
 * @description
 *     If wpdtrt-plugin-boilerplate is loaded as a dependency
 *     get the latest release of wpdtrt-plugin-boilerplate.
 *     This has to run before `version_replace`
 *     so that the correct version information is available
 * @memberOf gulp
 */
gulp.task("version_update", () => {


    if ( is_boilerplate() || is_travis() ) {
        return true;
    }


    gulp_helper_taskheader(
        "4a",
        "Version",
        "Bump",
        "Update Composer dependencies"
    );


    // return stream or promise for run-sequence
    return gulp.src(dummyFile, {read: false})
        .pipe(shell([
            "composer update --no-interaction --no-suggest"
        ]));
});


/**
 * @function version_replace
 * @summary Replace version strings using the version set in package.json
 * @memberOf gulp
 */
gulp.task("version_replace", () => {


    gulp_helper_taskheader(
        "4b",
        "Version",
        "Bump",
        "Replace version strings"
    );


    return wpdtrtPluginBump({
        root_input_path: "",
        wpdtrt_plugin_boilerplate_input_path: get_boilerplate_path()
    });
});


/**
 * @function version_update_autoload
 * @summary Regenerate the list of PHP classes to be autoloaded
 * @memberOf gulp
 */
gulp.task("version_update_autoload", () => {


    if ( is_travis() ) {
        return true;
    }


    gulp_helper_taskheader(
        "4c",
        "Version",
        "Generate",
        "List of classes to be autoloaded"
    );


    // regenerate autoload files
    return gulp.src(dummyFile, {read: false})
        .pipe(shell([
            "composer dump-autoload --no-interaction"
        ]));
});
```