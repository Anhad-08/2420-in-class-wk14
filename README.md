# Week 14 lab

1) cloud-config.yaml code

```yaml
#cloud-config
# You will need to edit this file before creating your new servers
users:
  - name: anhad # new user-name, your first name, all lower case
    primary_group: anhad #same as user-name
    groups: sudo
    shell: /bin/bash
    sudo: ["ALL=(ALL) NOPASSWD:ALL"]
    ssh-authorized-keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAINtvY0lsYLw1w8RDCsvQgEOKvbGl2hmxwfKXq4464iTH # your public SSH key used to connect to your Droplets

write_files:
  - owner: root:root
    path: /etc/caddy/Caddyfile
    content: |
      :80 {
        root * /mnt/share
        file_server browse
      }

package_update: true
package_upgrade: true

packages:
  - ripgrep
  - rsync
  - git
  - nfs-common # add necessary packages to complete the exercise. Git and nfs package.

disable_root: true

runcmd:
  - sed -i -e '/^PermitRootLogin/s/^.*$/PermitRootLogin no/' /etc/ssh/sshd_config
  - systemctl restart ssh
  - useradd -rmd /home/caddy -s /usr/sbin/nologin caddy
  - mkdir -p /mnt/share
  ```


2) ro mount file code
```ini
[Unit]
Description=Mount NFS Share /mnt/share
After=network-online.target
Wants=network-online.target

[Mount]
What=10.100.0.4:/3 1493625d4e1faec-30b9-4096-afc4-c256813aad2c
Where=/mnt/share
Type=nfs
Options=nconnect=8,ro
TimeoutSec=30

[Install]
WantedBy=multi-user.target
```
3) Created Droplet screenshot
![alt text](<Screenshot 2026-04-07 145647.png>)


4) Network file storage 
![alt text](image-1.png)


5) rw share.mount status 
![alt text](<Screenshot 2026-04-10 103929.png>)

6) ro caddy.service status 
![alt text](<Screenshot 2026-04-10 103954.png>)

7) ro mnt-share.mount status 
![alt text](<Screenshot 2026-04-10 104020.png>)

8) File server
![alt text](image-2.png)



