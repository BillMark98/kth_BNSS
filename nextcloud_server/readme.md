# Nextcloud Implementation

Nextcloud is the safe-home for all the data of our emolyers in ACME-Stockholm, for accessing and sharing files, calendars, contacts, mail and more from any device. To make our Nextcloud service available from the internet securely, using a publicly certified donmain name and adding SSL encryption to our traafic is necesary.

In our case, we introduce a proxy between nextcloud and the internet, which encrypts all traffic to the clients, and does the load blalancing job.
By doing this we have the ability to add a container for [Let's Encrypt](https://letsencrypt.org/) certificate handling.

In our structure we include a reverse proxy, a container for Let's Encrypt certificate handling, database and Nextcloud. We uses the popular nginx-proxy and docker-letsencrypt-nginx-proxy-companion containers. We choose postgres as our database and php-fpm as our web server.
This combination of the [nginxproxy/nginx-proxy](https://github.com/nginx-proxy/nginx-proxy) and [nginxproxy/acme-companion](https://github.com/nginx-proxy/acme-companion) containers creates a fully automated https encryption of the nextcloud installation without worrying about certificate generation, validation or renewal.

### Router Configuration

To allow network clients to connect to our network, we need bind our dynamic public IP address to a registered static domain name. 
To expose our nextcloud web server inside the companies network to the internet, we need to configure a port forwarding rule.

1. login to [Asus router configuration webpage](http://router.asus.com)
2. go to `Advanced Settings` - `WAN` - `DDNS` and enable the DDNS Client.
   1. enter your domain name for the Nextcloud server, in our case, we aquired a free one from Asus `acmestockholmcenter.asuscomm.com`
   2. choose `none` for HTTPS/SSL Certificate, because we set up this in our proxy server.
   3. press `Apply` button and wait a while
3. go to `Advanced Settings` - `WAN` - `Virtual Server / Port Forwarding`, enable port-forwarding and press `Add profile`
   1. choose a name
   2. choose `TCP` in protocol
   3. put `80` `8080` `443` in the External Port
   4. pu in the internal IP Adress of our server, in our case `192.168.1.100`
   5. press `OK` and check if it works

### proxy and web build up

**This setup only works with a valid domain name on a server that is reachable from the internet.**

1. open `docker-compose.yml`
   1. insert your nextcloud domain behind `VIRTUAL_HOST=`and `LETSENCRYPT_HOST=`(in our case, acmestockholmcenter.asuscomm.com)
   2. enter a valid email behind `LETSENCRYPT_EMAIL=`
   3. put `privileged: true` in the `services:` `db:` section
2. choose a password for the database user nextcloud in `db.env` behind `POSTGRES_PASSWORD=`
3. run `docker-compose build --pull` to pull the most recent base images and build the custom dockerfiles
4. start nextcloud with `docker-compose up -d`

Now if the system is up and running successfully, we should be able to access our nextcloud website through our registered domain name with secured https protocol from anywhere else in the world!