## Login via SSH to your new server

- Great now you can close the console window and Hyper-V manager window. We are now going to access our server via SSH. Whatever client you use IE Putty, WinSCP, Penguinet etc we can now access our fully functional Ubuntu server on Windows 10.

- In your SSH client settings:
1. Host: hostname (The hostname you applied during OS install)
2. Username you created
3. Password you created
4. Port 22 for now

![](https://github.com/GaryCornell/Win-10-Hyper-V-Ubuntu-16.x-Perfect-Dev-Server/blob/master/screens/ssh1.PNG?raw=true)

TADA!

![](https://github.com/GaryCornell/Win-10-Hyper-V-Ubuntu-16.x-Perfect-Dev-Server/blob/master/screens/ssh2.PNG?raw=true)

- Now we need to make a few edits so the sudo user has root (superuser) privileges.
1. Run the following commands
`sudo su`
- Enter your password
- Now you are root

2. Type
`visudo`
- In the file where you see the following:
`root    ALL=(ALL:ALL) ALL`
### Underneath it add the user you created during OS install IE
`newuser    ALL=(ALL:ALL) ALL`

-and save file

3. Edit sshd config you want to edit the following values
`nano /etc/ssh/sshd_config`

- Change the following

**Port** something high ex 20434

**PermitRootLogin** no

**X11Forwarding** no

- Then, at the end of the file, after UsePAM yes, add the following lines:

`UseDNS no`

`AllowUsers newuser` ( The one you created during OS install)

`Ciphers aes256-gcm@openssh.com,aes128-gcm@openssh.com,aes256-ctr,aes128-ctr`

`MACs hmac-sha2-512-etm@openssh.com,hmac-sha2-256-etm@openssh.com,umac-128-etm@openssh.com,hmac-sha2-512,hmac-sha2-256,hmac-ripemd160`

`KexAlgorithms diffie-hellman-group-exchange-sha256,diffie-hellman-group14-sha1,diffie-hellman-group-exchange-sha1`

- Reload SSH server

`service ssh reload`

These are simple but very good security practices that should also be applied to a production server that make a big difference. Never use the default ports for SSH or FTP, since its a local server you don't necessarily have to make these changes but I suggest getting in the habit of good security practices.

### Now open a new SSH window but don't close the current one just yet. Add in the new port for this server and try to connect, if all goes well you can now close the old window as you are now logged in over the new port which is what you will use for now on.

We can move on to [Install Software...](https://github.com/GaryCornell/Win-10-Hyper-V-Ubuntu-16.x-Perfect-Dev-Server/wiki/Install-Software)