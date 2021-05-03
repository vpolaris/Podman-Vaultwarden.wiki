Here some notes to provide, static IPv4, disable IPv6, configure hostname, /etc/resolv.conf, /etc/wsl.conf /etc/hosts and enable systemd and install Podman


## WSL 2 SET IP MANUAL
```
sudo nano /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
network: {config: disabled}
```
```
sudo nano /etc/netplan/01-network-lo.yaml
```
```
network:
  version: 2
  renderer: networkd
  ethernets:
    lo:
      link-local: [ ipv4 ]
      dhcp4: no
      addresses:
        - 127.0.0.1/8
```
```
sudo nano /etc/netplan/01-network-eth0.yaml
```
```
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      link-local: [ ipv4 ]
      dhcp4: no
      addresses:
        - 172.23.96.2/20
      gateway4: 172.23.96.1
      nameservers:
        addresses: [9.9.9.9,1.1.1.1]
```
## SET /etc/wsl.conf
```
sudo bash -c 'echo "[network]" > /etc/wsl.conf
sudo bash -c 'echo "generateResolvConf = false" >> /etc/wsl.conf'
sudo bash -c 'echo "generateHosts = false" >> /etc/wsl.conf'
```
## SET /etc/resolv.conf
```
sudo bash -c 'echo "nameserver 9.9.9.9" > /etc/resolv.conf'
sudo bash -c 'echo "nameserver 1.1.1.1" >> /etc/resolv.conf'
sudo chattr +i /etc/resolv.conf
```

## Set Hostname
```
hostnamectl set-hostname podman.infra.lan
```
## SET /etc/hosts
```
sudo bash -c 'echo "127.0.0.1       localhost" > /etc/hosts'
sudo bash -c 'echo "127.0.1.1       WindowsHostName WindowsHostName.localdomaine" >> /etc/hosts'
sudo bash -c 'echo "172.23.96.2     podman podman.infra.lan"  >> /etc/hosts'
sudo chattr +i /etc/hosts
```
Replace WindowsHostName with the  real name of you Windows Host Machine

## DISABLE IPV6

GRUB_CMDLINE_LINUX_DEFAULT="console=tty1 console=ttyS0 ipv6.disable=1"
```
sudo nano /etc/sysctl.d/10-ipv6-privacy.conf
```
```
net.ipv6.conf.all.use_tempaddr = 0
net.ipv6.conf.default.use_tempaddr = 0
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
```
```
sudo sysctl -p /etc/sysctl.d/10-ipv6-privacy.conf
```

## ENABLE Systemd

+ Source: https://github.com/DamionGans/ubuntu-wsl2-systemd-script

```
wget https://raw.githubusercontent.com/DamionGans/ubuntu-wsl2-systemd-script/master/start-systemd-namespace -O start-systemd-namespace
wget https://raw.githubusercontent.com/DamionGans/ubuntu-wsl2-systemd-script/master/enter-systemd-namespace -O enter-systemd-namespace
wget https://raw.githubusercontent.com/DamionGans/ubuntu-wsl2-systemd-script/master/ubuntu-wsl2-systemd-script.sh -O ubuntu-wsl2-systemd-script.sh
chmod u+x ubuntu-wsl2-systemd-script.sh
./ubuntu-wsl2-systemd-script.sh
```

## Install Podman
```
source /etc/os-release
sudo sh -c "echo 'deb http://download.opensuse.org/repositories/devel:/kubic:/libcontainers:/stable/x${NAME}_${VERSION_ID}/ /' > /etc/apt/sources.list.d/devel:kubic:libcontainers:stable.list"
wget -nv https://download.opensuse.org/repositories/devel:kubic:libcontainers:stable/x${NAME}_${VERSION_ID}/Release.key -O Release.key
sudo apt-key add - < Release.key
sudo apt-get update -qq
sudo apt-get -qq -y install podman
```
```
podman info
```
```
addgroup docker
```
## SET Port forwarding
Launch powershell in admin mode
```
netsh interface portproxy add v4tov4 listenport=443 listenaddress=0.0.0.0 connectport=443 connectaddress=172.23.96.2
```

Connectport must be the same as mapped container port (the one exposed by the container during setup)

Listenport is the port to open on the Windows Machine, should be the same as Connectport but may differ is the port is already affected to another service on local computer

A good approach
https://www.youtube.com/watch?v=yCK3easuYm4

## Launch WSL at startup

+ Follow this process  
https://medium.com/swlh/how-to-run-ubuntu-in-wsl2-at-startup-on-windows-10-c4567d6c48f1
