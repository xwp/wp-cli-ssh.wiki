`wp ssh` generally works well on both Unix-like system and Windows, there is just a little bit more configuration. The example below shows how to execute WP-CLI commands against a Vagrant virtual machine.


## Vagrant sample setup

This example below uses a Vagrant machine provisioned by [WP Vagrant Boxes](https://github.com/tierra/wp-vagrant).

1. Checkout the project
2. Run `vagrant up` to get a Linux box running a WP site at http://wordpress-php53.local/
3. Run `vagrant ssh` to make sure you can ssh into the box


## WP-CLI local setup

The following assumes that you have WP-CLI installed globally so you can execute `wp ...` commands from anywhere on your Windows computer.

1. Check out this `wp-cli-ssh` project to anywhere you like. Let's assume it's a dev dependency of your PHP project so it ends up in a place like `C:\project\vendor\x-team\wp-cli-ssh`
2. Create a `wp-cli.local.yml` file in `C:\project`
3. Make it look like this:


    require:
      - ../vendor/x-team/wp-cli-ssh/wp-cli-ssh.php
    
    ssh:
      vagrant:
        cmd: ssh -i C:\Users\You\.vagrant.d\insecure_private_key -q vagrant@wordpress-php53.local %cmd%
        path: /vagrant/wordpress/build


## Running `wp ssh`

Now you can run `wp ssh` as you would on a Linux box, e.g.:

    wp ssh cli info --host=vagrant

You'll also want to read about [proper quoting](./Quoting-subcommands-and-their-arguments) of the commands. That's all.