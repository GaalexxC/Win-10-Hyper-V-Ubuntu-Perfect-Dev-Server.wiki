## Compile latest Nginx with Latest OpenSSL from source

I have been compiling Nginx and OpenSSL from source for several years now, its the best way to install the latest Nginx with the most up to date security features. Unfortunately most Linux distro repos are far behind in OpenSSL versions and this is not good. People say you shouldn't jump ahead to releases that are not tested and officially released by the developers, well this is not always true. When it comes to security you can never wait to make sure your software is as secure as the most recent versions can provide. I have never had a problem installing Nginx using this method and I am confident in knowing I have the latest OpenSSL features compiled with my Nginx webserver.

### A nice benefit from doing it this way is you can choose which functions and modules you want to compile Nginx with. Want a custom module then this is the way to do it.

## Notes

1. Do not use this method if you have Nginx installed already via apt, this is for a fresh server with no Nginx installed whatsoever.
2. This does not install OpenSSL on your system it uses the latest OpenSSL binary source for compilation with Nginx.
3. Because we are compiling from source we will need to create some directories manually as well as the NGINX systemd / init service files.

## Grab Latest Sources
- At the time of this post the latest versions are:
   - Nginx 1.13.6 [Check for latest version](http://nginx.org/en/download.html)
   - OpenSSL 1.1.0g [Check for latest version](https://www.openssl.org/source/)

Its a simple and straight forward install and takes about 5-8 minutes or so.

## Lets Begin

This install MUST be done as root so `sudo su` to your server and lets get started

- First grab dependencies needed to build

`apt install build-essential libpcre3 libpcre3-dev zlib1g-dev libxslt1-dev libgd-dev libgeoip-dev libperl-dev`

- Now grab the sources

`cd /opt`

`wget https://www.openssl.org/source/openssl-1.1.0g.tar.gz`

`wget http://nginx.org/download/nginx-1.13.6.tar.gz`

## Untar and enter Nginx source

`tar -zxvf openssl-1.1.0g.tar.gz`

`tar -zxvf nginx-1.13.6.tar.gz`

`cd nginx-1.13.6/`

## Configure & Build

- The following configuration will suit most needs but if you have other modules you want to include or custom paths feel free to add them. Most important is path to OpenSSL source and http2 module

`./configure --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --modules-path=/usr/lib/nginx/modules --conf-path=/etc/nginx/nginx.conf --error-log-path=/var/log/nginx/error.log --http-log-path=/var/log/nginx/access.log --pid-path=/var/run/nginx.pid --lock-path=/var/run/nginx.lock --http-client-body-temp-path=/var/cache/nginx/client_temp --http-proxy-temp-path=/var/cache/nginx/proxy_temp --http-fastcgi-temp-path=/var/cache/nginx/fastcgi_temp --http-uwsgi-temp-path=/var/cache/nginx/uwsgi_temp --http-scgi-temp-path=/var/cache/nginx/scgi_temp --user=nginx --group=nginx --with-http_ssl_module --with-http_realip_module --with-http_addition_module --with-http_sub_module --with-http_dav_module --with-http_flv_module --with-http_mp4_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_random_index_module --with-http_secure_link_module --with-http_stub_status_module --with-http_auth_request_module --with-http_xslt_module=dynamic --with-http_image_filter_module=dynamic --with-http_geoip_module=dynamic --with-http_perl_module=dynamic --with-threads --with-stream --with-stream_ssl_module --with-stream_geoip_module=dynamic --with-http_slice_module --with-mail --with-mail_ssl_module --with-file-aio --with-http_v2_module --with-openssl=/opt/openssl-1.1.0f --with-cc-opt='-g -O2 -fstack-protector-strong -Wformat -Werror=format-security -Wp,-D_FORTIFY_SOURCE=2' --with-ld-opt='-Wl,-Bsymbolic-functions -Wl,-z,relro -Wl,--as-needed'`

`make`

`make install`

## Run the following to check your install

`nginx -V`

- You should see the latest version of Nginx compiled with the latest OpenSSL.

## Create a NGINX systemd service file

`nano /lib/systemd/system/nginx.service`

- Insert the following

[nginx.service](https://github.com/GaryCornell/Win-10-Hyper-V-Ubuntu-16.x-Perfect-Dev-Server/blob/master/configs/nginx.service)

`chmod 0644 /lib/systemd/system/nginx.service`

`systemctl enable nginx.service`

## Create a NGINX init service file

`nano /etc/init.d/nginx`

- Insert the following

[nginx](https://github.com/GaryCornell/Win-10-Hyper-V-Ubuntu-16.x-Perfect-Dev-Server/blob/master/configs/nginx)

`cd /etc/init.d/`

`sudo chmod u+x nginx`

`update-rc.d nginx defaults`

## Optimized nginx.conf

[nginx.conf](https://github.com/GaryCornell/Win-10-Hyper-V-Ubuntu-16.x-Perfect-Dev-Server/blob/master/configs/nginx.conf)

## Create vhosts.conf

`mkdir /etc/nginx/conf.d`

`nano /etc/nginx/conf.d/vhosts.conf`

- Insert the following

[vhosts.conf](https://github.com/GaryCornell/Win-10-Hyper-V-Ubuntu-16.x-Perfect-Dev-Server/blob/master/configs/vhosts.conf)