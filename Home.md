The following are repeated and useful checks/cmds used. They should make their way into the script at some point.

# Status.
> python -version
> uname -a #this gets the type of linux
> sudo crontab -e
> sudo nano /etc/hostname     # this is the name of the device
> sudo nano /etc/hosts        # links IP addresses and alias names

## Language.
> nano /etc/default/locale
> cat /etc/locale.gen | egrep -i "en"
LANG=en_GB.UTF-8 

# Updates.
> sudo apt-get update -y && sudo apt upgrade -y
> dpkg


# Security.

## Tables and routing.
> cat /etc/sysctl.conf # iptables
          net.ipv6.conf.all.disable_ipv6=1
          net.ipv6.conf.default.disable_ipv6=1
## UFW
> sudo ufw allow 22 80 443
> sudo nano /etc/default/ufw -> ipv6=No

## Users and Groups.
> sudo useradd <name>

# Ansible
> ansible-playbook <name-of-playbook>.yml -k

# Standard Install Jobs.
> sudoo apt-get install ssh ufw



# Known Errors.
 - gdk_cursor_new_for_display
> export DISPLAY=:0