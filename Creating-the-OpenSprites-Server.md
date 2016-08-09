1. Create a new 64bit Ubuntu LTS installation.
2. Log in via SSH into the root account.
3. Update packages using `apt-get update` and `apt-get upgrade`.
4. Change the hostname with `hostname opensprites` and edit `/etc/hostname`, and then reboot.
5. Create a new non-root user to work with: `useradd osuser`, `mkdir /home/osuser`, `mkdir /home/osuser/.ssh`, 
`chmod 700 /home/osuser/.ssh`.
6. Create a strong password for the non-root user with `passwd osuser`.
7. Open the sudoers file by running `visudo`. Add the line `osuser ALL=(ALL) ALL`.
8. On your local machine, use `ssh-keygen -t rsa` to generate a new RSA key for authentication.
9. You will now need to copy _id_rsa.pub_ to the server with `ssh-copy-id osuser@<host>`.
10. 