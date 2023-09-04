## Choose VPSes (or Cloud Platforms)

- Vultr, Linode, AWS/GCP (Goldenbullet Cloud Platform) etc...
- Choose whatever you like

## Choose Operating System

- RHEL families (Fedora/CentOS Stream/Alma/Rocky), Debian/Ubuntu, or SUSE...?
- Choose your favourite curses! (or what you're accustomed to using)
    - We will use Docker in anyway, so it doesn't matter what we use

## Setup Akkoma instance

- Set up VPS instances as you see fit
- **From now on, we will assume that you are using the RHEL family**
    - The commands wouldn't be that different no matter whichever one you use, would they?
- **Don't forget to set up your Firewall before you begin**
    - For Linode/Vultr and the like: iptables is a pain in the ass, so put it off for now and set up a firewall in the control panel for now.
        - Sometimes firewalld is enabled by default. You can use it if you like, but I hate it to death.

### Create user, put SSH key, sshd configuration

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

### Install packages

- only git and docker
- Docker: See also https://docs.docker.com/engine/install/centos/

```shell
# for clone repositories
sudo dnf install -y git

# docker
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
## This isn't a recommendation, but I don't want to type sudo over and over and over and over and over and over again.
sudo usermod -aG docker jadiunr

# I'm not saying anything bad, so put it in.
sudo dnf install -y bash-completion
```

### Setup Akkoma with Docker

https://docs.akkoma.dev/stable/installation/docker_en/
