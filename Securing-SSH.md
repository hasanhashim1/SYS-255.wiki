Securing ssh:
the commands that I use for part one:
echo 'admin ALL=(ALL) All' >> /etc/sudoers
ssh dhcp01-hasan
cat /var/log/secure | grep "not met"

the commands that I use for part two:
whoami
id root