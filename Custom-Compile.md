## Compile latest Nginx with Latest OpenSSL from source

- I have been compiling Nginx and OpenSSL from source for several years now, its the best way to install the latest Nginx with the most up to date security features. Unfortunately most Linux distro repos are far behind in OpenSSL versions and this is not good. People say you shouldn't jump ahead to releases that are not tested and officially released by the developers, well this is not always true. When it comes to security you can never wait to make sure your software is as secure as the most recent versions can provide. I have never had a problem installing Nginx using this method and I am confident in knowing I have the latest OpenSSL features compiled with my Nginx webserver.

## Notes

1. Do not use this method if you have Nginx installed already via apt, this is for a fresh server with no Nginx installed whatsoever.
2. This does not install OpenSSL on your system it uses the latest OpenSSL source for compilation with Nginx.
3. Because we are compiling from source we will need to create some directories manually as well as the NGINX systemd / init service files.

## Grab Latest Sources
- At the time of this post the latest versions are:
   - Nginx 1.13.2 [Check for latest version](http://nginx.org/en/download.html)
   - OpenSSL 1.1.0f [Check for latest version](https://www.openssl.org/source/)

Its a simple and straight forward install and takes about 5 minutes or so.

## Lets Begin

