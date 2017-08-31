**Configuration**

- Run `composer update` if package is not installed.
- Ensure Composer autoload is loaded in wp-config.php or anytime before the 'muplugins_loaded' action is fired;
- MU plugin that, at least, contains this code:


What is actually logged depends on the value of WP_DEBUG_LOG constant.
When WP_DEBUG_LOG is set to true, Wonolog will log everything.


A log can be customized with more information.The most important ones being the channel and the level of the log event.

```
do_action( 'wonolog.log', [
    'message' => 'Something happened.',
    'channel' => 'DEBUG',
    'level'   => 100,
    'context' => [],
] );
```