Varies from the previous attempt at a home server, as a lot of time has passed and we now have access to a 64bit version of Raspberry Pi OS.

# Environment Setup

## OS Install

We don't need a desktop GUI for this as everything will be done via SSH or web based GUI, so use Raspberry Pi imager to burn `Raspberry Pi OS Lite (64-bit) 2023-05-03` to SD card.

Update and upgrade (obviously)!
```console
sudo apt update
sudo apt upgrade
```

## Docker installation

Use the docker Linux installation script.
```console
curl -sSL https://get.docker.com | sh
```

Give the standard user access to the docker group
```console
sudo usermod -aG docker <username>
```


## Portainer installation

note to self: 8000 may not

```console
sudo docker volume create portainer.data

sudo docker run -d -p 9443:9443 --name portainer \
    --restart=always \
    -v /var/run/docker.sock:/var/run/docker.sock \
    -v portainer.data:/data \
    portainer/portainer-ce:linux-arm
```


## PiHole installation