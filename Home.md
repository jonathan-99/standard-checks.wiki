The following are repeated and useful checks/cmds used. They should make their way into the script at some point.

# Status.
> python -version
> uname -a #this gets the type of linux
> sudo crontab -e
> sudo nano /etc/hostname     # this is the name of the device
> sudo nano /etc/hosts        # links IP addresses and alias names
> systemctl status|start|restart|stop <name>.service # if a system isn't functioning

## Networking tests
### Own IP address sometimes fails so, set static and set up crontab to enforce it.
> sudo ip addr 192.168.x.x <interface like eth0>
Within /etc/networking/interfaces
 iface eth0 inet static
 address 192.168.x.x
 netmask 255.255.255.0
 gateway 192.168.y.y
> sudo crontab -e
  * 01 * * * * sudo ip addr 192.168.x.x <interface like eth0> 2>&1
### Other command checks
> ping -c 4 8.8.8.8
> traceroute 8.8.8.8
> uptime
> ifconfig -a
> route -n
>> route add|del default gw home.router.gateway.address
> sudo chmod +x <filename>.sh    # this changes a file to be executable

## Processing and Ports
> netstat -ltnup
> ps -aux
> sudo kill -9 <pid>
> sudo nohup python3 <name> & # this puts it as a background task and removes it from user, so you can disconnect and continue 

## Interfaces
> cat /etc/network/interfaces -> auto eth0, iface eth0 inet dhcp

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
> sudo ufw status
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