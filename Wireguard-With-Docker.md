# Ubuntu Droplet & Docker

## Digital Ocean Droplet

Create a Digital Ocean account and create a Ubuntu 20.04 droplet with a regular intel CPU and no additional addons. Data center is up to you, but I chose San Francisco. 

## Install Docker on Droplet

Launch the console from the Digital Ocean website. Install necessary tools with "sudo apt install apt-transport-https ca-certificates curl software-properties-common -y". Add the docker key with "curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -" then add the docker repo with "sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable""
Switch to the correct repo with "apt-cache policy docker-ce" and install docker with "sudo apt install docker-ce -y". 

## Install Docker-Compose on Droplet

Use the command sudo curl -L "https://github.com/docker/compose/releases/download/1.27.4/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose" and finish by setting the permissions with "sudo chmod +x /usr/local/bin/docker-compose"

# Wireguard

## Setup Wireguard

Create directories with "mkdir -p ~/wireguard/" and "mkdir -p ~/wireguard/config/"
Continue by creating a docker-compose.yml file in the wireguard folder using "nano ~/wireguard/docker-compose.yml". Paste the contents inside the quotation marks into the yml file: 
"version: '3.8'
services:
  wireguard:
    container_name: wireguard
    image: linuxserver/wireguard
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=America/Chicago
      - SERVERURL={IP address}
      - SERVERPORT=51820
      - PEERS=pc1,pc2,phone1
      - PEERDNS=auto
      - INTERNAL_SUBNET=10.0.0.0
    ports:
      - 51820:51820/udp
    volumes:
      - type: bind
        source: ./config/
        target: /config/
      - type: bind
        source: /lib/modules
        target: /lib/modules
    restart: always
    cap_add:
      - NET_ADMIN
      - SYS_MODULE
    sysctls:
      - net.ipv4.conf.all.src_valid_mark=1"
Set the SERVERURL to the server's public IPV4 address (found in the droplet's network settings) and save the file. 

## Start Wireguard

Change into wireguard directory with "cd ~/wireguard/"
Run docker with "docker-compose up -d"

## IPhone Test

Download the Wireguard app on your mobile device.
Create a QR code in the console with "docker-compose logs -f wireguard".
Scan the QR code with the app to create a tunnel and begin running the VPN on your device.

## Laptop Test

Download the Wireguard config files and the Wireguard application to your laptop.
Run the Wireguard app and create a tunnel using the configuration file to start the VPN on your laptop.

# Appendix
Image of original IP address on phone: 
![](https://github.com/Kameron-Eaton/ArchlinuxInstall/blob/main/Image%20(1).jpeg)
Image of VPN running:
![](https://github.com/Kameron-Eaton/ArchlinuxInstall/blob/main/Image.jpeg)
Image of IP address with VPN running on phone:
![](https://github.com/Kameron-Eaton/ArchlinuxInstall/blob/main/Image%20(2).jpeg)

 