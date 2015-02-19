The basic usage is simple but when the WP-CLI command contains options, proper quoting is necessary. This page shows how to do it.


## Basic usage

For a simple command like `wp cli info`, the SSH version can be just as simple:
    
    wp ssh cli info --host=vagrant

No quoting, no problem, works just fine.


## Options / flags

For a command that contains a flag / switch, e.g., `wp cli check-update --patch`, the subcommand **must be quoted**, preferably with **double quotes** as they work on both Unix-like systems and Windows:

    wp ssh "cli check-update --patch" --host=vagrant

The reason for quoting is that without it WP-CLI would think that the `--patch` option belongs to the `ssh` command and fail with an error.


## Options with values

Some command options take values, e.g., `wp cli info --format=json` or `wp core install title='My WordPress Site'`. Simple values don't need any quoting or can use optional single quotes like this:

    wp ssh "cli check-update --format=json" --host=vagrant
    wp ssh "cli check-update --format='json'" --host=vagrant

Values with a space need quoting and **single quotes** are the way to go:

    wp ssh "core install --title='My WordPress Site'" --host=vagrant

Here you can see that double quotes from the previous rule make this easy because there is no need to escape single quotes inside another pair of single quotes.

Note that single quotes should be used even if the host system is Windows because the command will ultimately be executed on a Unix-like system.


## Summary

 - If you want to be absolutely safe, enclose the **whole WP-CLI subcommand in double quotes** and the **option values in single quotes**.
 - Single quotes are not necessary if the value is simple enough.
 - Double quotes are not necessary if the subcommand doesn't contain any options.