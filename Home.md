The following are repeated and useful checks/cmds used. They should make their way into the script at some point.

# Status.
> python -version <br>
> uname -a #this gets the type of linux <br>
> sudo crontab -e <br>
> sudo nano /etc/hostname     # this is the name of the device <br>
> sudo nano /etc/hosts        # links IP addresses and alias names <br>
> systemctl status|start|restart|stop <name>.service # if a system isn't functioning <br>

## Networking tests
### Own IP address sometimes fails so, set static and set up crontab to enforce it.
> sudo ip addr 192.168.x.x <interface like eth0> <br>
Within /etc/networking/interfaces <br>
 iface eth0 inet static <br>
 address 192.168.x.x <br>
 netmask 255.255.255.0 <br>
 gateway 192.168.y.y <br>
> sudo crontab -e <br>
  * 01 * * * * sudo ip addr 192.168.x.x <interface like eth0> 2>&1 <br>

### Interface
> sudo ifdown eth0 # if you can't ping, network appears to be down.<br> 
> sudo ifup eth0 <br>

### Other command checks
> ping -c 4 8.8.8.8 <br>
> arp -a # sometimes this doesn't return anything, so it might be worth adding a crontab nmap scan <br>
 02 * * * * sudo nmap -sL 192.168.x.1-254 # no port, just host <br>
> traceroute 8.8.8.8 <br>
> uptime <br>
> ifconfig -a <br>
> route -n <br>
 route add|del default gw home.router.gateway.address <br>
> sudo chmod +x <filename>.sh    # this changes a file to be executable <br>

## Processing and Ports
> netstat -ltnup <br>
> ps -aux <br>
> sudo kill -9 <pid> <br>
> sudo nohup python3 <name> & # this puts it as a background task and removes it from user, so you can disconnect and continue  <br>

## Language.
> nano /etc/default/locale <br>
> cat /etc/locale.gen | egrep -i "en"
LANG=en_GB.UTF-8 <br>

# Updates.
> sudo apt-get update -y && sudo apt upgrade -y <br>
> dpkg <br>


# Security.

## Tables and routing.
> cat /etc/sysctl.conf # iptables <br>
          net.ipv6.conf.all.disable_ipv6=1 <br>
          net.ipv6.conf.default.disable_ipv6=1 <br>
## UFW
> sudo ufw allow 22 80 443 <br>
> sudo ufw status <br>
> sudo nano /etc/default/ufw -> ipv6=No <br>

## Users and Groups.
> sudo useradd <name> <br>

# Ansible
> ansible-playbook <name-of-playbook>.yml -k <br>

# Standard Install Jobs.
> sudoo apt-get install ssh ufw <br>



# Known Errors.
 - gdk_cursor_new_for_display <br>
> export DISPLAY=:0 <br>