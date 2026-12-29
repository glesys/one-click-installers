# WordPress
> Preconfigured with Apache, MySQL and Let's Encrypt certificate for your domain. Start blogging in no time!

## Logging in

WordPress is installed during provisioning with a generated administrator
password. Log in to the server with SSH to read it:

```shell
sudo cat /root/wordpress-credentials.txt
```

Log in at `/wp-admin`, preferably after HTTPS is working, and remove the
file once the password is stored somewhere safe.

## Accounts and files

WordPress is located in `/var/www/wordpress/public`. PHP runs as the system
account `wp-runtime`, which owns those files but has no sudo permissions, login
shell or home directory. Do not add it to the `sudo` group.

Run WP-CLI as that account, never as root:

```shell
sudo -u wp-runtime wp plugin list --path=/var/www/wordpress/public
```

## If the certificate could not be issued

This happens when DNS did not point to the server during provisioning. The site
is then served over HTTP. Correct DNS and run:

```shell
sudo certbot --apache -d example.com --redirect
sudo -u wp-runtime wp option update home https://example.com --path=/var/www/wordpress/public
sudo -u wp-runtime wp option update siteurl https://example.com --path=/var/www/wordpress/public
```
