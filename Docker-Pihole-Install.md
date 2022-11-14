# Contents
1. [DOCKER INSTALL](#Docker-Install)
2. [PIHOLE INSTALL](#Pihole-Install)
3. [IMAGE OF PAGE](#Image)

# Docker Install

I will be installing docker on the Arch installation. The command "sudo pacman -S docker" will download docker. The compose plugin will also be needed to continue with the pihole installation, so also run the command "sudo pacman -S docker-compose". 

# Pihole Install

Start with an open terminal and run docker with the command "sudo systemctl start docker". Once docker is running, pull the pihole application from the docker hub using "docker pull pihole/pihole". The next step is to configure the DNS in the resolve.conf file and change it to 8.8.8.8 which is Google's default DNS. After the DNS is set, the next step is to create a docker-compose.yml file that compose will use when running. 

## Compose file

Open a file by typing "nano docker-compose.yml". This will create a new file that can be edited. Configure the file by adding the relevant information including version number, container name, ports, environment information, volumes, dns, and restart configuration. White space matters when entering this information, so use the internet or other information to ensure the information is correct as well as correctly formatted. Save the file.

## Run docker compose

Run docker compose with "sudo docker-compose up -d". Continue by moving inside of the pihole container with "sudo docker exec -it pihole bash". The input in the console will change from your username to a different one. This is how you know you're in the container. Continue by changing the pihole password using "pihole -a -p". Then type exit to exit the container and return to your default terminal. This concludes the pihole installation. To ensure that it works, open a browser and type "http://localhost/admin/" and it will take you to a pihole login page. Login and you will see the interface shown in the image below. If you see this screen then everything worked and pihole is successfully installed. 

# Image

![](https://github.com/Kameron-Eaton/ArchlinuxInstall/blob/main/Screenshot%20(73).png)