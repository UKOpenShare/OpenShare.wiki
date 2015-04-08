

    jkozak@vm-ass:~$ sudo apt-get update
    jkozak@vm-ass:~$ sudo apt-get install linux-image-generic-lts-raring linux-headers-generic-lts-raring
    jkozak@vm-ass:~$ sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys [removed]
    jkozak@vm-ass:~$ echo deb https://get.docker.io/ubuntu docker main | sudo tee -a /etc/apt/sources.list.d/docker.list
    jkozak@vm-ass:~$ sudo apt-get update
    jkozak@vm-ass:~$ sudo apt-get install lxc-docker
    jkozak@vm-ass:~$ sudo reboot
