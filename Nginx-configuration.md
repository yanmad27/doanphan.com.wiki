# Nginx configuration

1.Step One—Add Nginx Repository. To add the CentOS 7 EPEL repository, open terminal and use the following command:

> `sudo yum install epel-release`

2.Step Two—Install Nginx. Now that the Nginx repository is installed on your server, install Nginx using the following yum command:

> `sudo yum install nginx`

   After you answer yes to the prompt, Nginx will finish installing on your virtual private server (VPS).

3.Step Three—Start Nginx Nginx does not start on its own. To get Nginx running, type:

> sudo systemctl start nginx

If you are running a firewall, run the following commands to allow HTTP and HTTPS traffic:

> `sudo firewall-cmd --permanent --zone=public --add-service=http`

> `sudo firewall-cmd --permanent --zone=public --add-service=https`

> `sudo firewall-cmd --reload`

You can do a spot check right away to verify that everything went as planned by visiting your server’s public IP address in your web browser (see the note under the next heading to find out what your public IP address is if you do not have this information already):

http://server_domain_name_or_IP/
You will see the default CentOS 7 Nginx web page, which is there for informational and testing purposes. It should look something like this:

CentOS 7 Nginx Default

If you see this page, then your web server is now correctly installed.

Before continuing, you will probably want to enable Nginx to start when your system boots. To do so, enter the following command:

> `sudo systemctl enable nginx`

Congratulations! Nginx is now installed and running!



## Default Server Root
The default server root directory is `/usr/share/nginx/html`. Files that are placed in there will be served on your web server. This location is specified in the default server block configuration file that ships with Nginx, which is located at `/etc/nginx/conf.d/default.conf`.

## Server Block Configuration
Any additional server blocks, known as Virtual Hosts in Apache, can be added by creating new configuration files in `/etc/nginx/conf.d`. Files that end with .conf in that directory will be loaded when Nginx is started.

## Nginx Global Configuration
The main Nginx configuration file is located at `/etc/nginx/nginx.conf`. This is where you can change settings like the user that runs the Nginx daemon processes, and the number of worker processes that get spawned when Nginx is running, among other things.