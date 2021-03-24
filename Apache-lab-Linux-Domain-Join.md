# Domain Join
1. in order to add linux to our windows AD we need to install realmd
2. the command to install it is: sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
3. now we need to add linux to our windows AD, the command for that is: realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local
4. now we need to make suer that is added we going to list realm, the command for that is: realm list
5. finly we need to logout and login but this time we going to login with our domain user 
   a. I used Windows to ssh to the linux and login through a user in out AD: ssh 
      alice@hasan.local@web01-hasan
6. To test that I used the following commands: "id","whoami", and "pwd"
7. we need to make suer that the linux computer is in the AD: go to your server and go to Active Directory Users and Computer, and go to computer and you will see the name of the comouter is there. 