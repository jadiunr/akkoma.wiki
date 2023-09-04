## Choose VPSes (or Cloud Platforms)

- Vultr, Linode, AWS/GCP (Goldenbullet Cloud Platform) etc...
- Choose whatever you like

## Choose Operating System

- RHEL families (Fedora/CentOS Stream/Alma/Rocky), Debian/Ubuntu, or SUSE...?
- Choose your favourite curses!
    - We will use Docker in anyway, so it doesn't matter what we use

## Setup Akkoma instance

- Set up VPS instances as you see fit
- **From now on, we will assume that you are using the RHEL family**
    - The commands wouldn't be that different no matter whichever one you use, would they?
- **Don't forget to set up your Firewall before you begin**
    - For Linode/Vultr and the like: iptables is a pain in the ass, so put it off for now and set up a firewall in the control panel for now.
        - Sometimes firewalld is enabled by default. You can use it if you like, but I hate it to death.

### Create user

- If you don't have it, make it.
- Don't operate everything root because it's creepy.

```shell
# at root user
# I think you know what I'm talking about, but make up your own username
useradd -s /bin/bash jadiunr
# Sometimes the sudo group isn't a wheel
usermod -aG wheel jadiunr
passwd jadiunr
sudo -u jadiunr -i
mkdir .ssh
chmod 700 .ssh
cat << 'EOS' > .ssh/authorized_keys
<<COPY YOUR PUBKEY>>
EOS
chmod 600 .ssh/authorized_keys
# Disable root login
# And disable password authentication
# You don't want to get fucked up by a bunch of continental fuckups, do you?
sudo vim /etc/ssh/sshd_config
sudo systemctl restart sshd
```

TBD