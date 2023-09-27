Commands to know:
sudo nano /etc/ssh/sshd_config: opens the sshd config file

To disable root login, use sudo nano /etc/ssh/sshd_config, then fine "PermitRootLogin" and replace "yes" with "no"
Save and quit and then run "sudo systemctl restart sshd" to apply these configs