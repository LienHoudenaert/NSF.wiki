# DO NOT ALLOW ZONETRANFERS

## SETUP:

**Install bind9:**

$ sudo apt-get install bind9 dnsutils -y

**DNS configuration:**

$ sudo nano /etc/systemd/resolved.conf

![Knipsel](https://user-images.githubusercontent.com/56309894/110615104-57507b80-8193-11eb-812e-acf19741e14c.JPG)

$ sudo nano /etc/netplan/ 00-installer-config.yaml

![Knipsel2](https://user-images.githubusercontent.com/56309894/110615459-be6e3000-8193-11eb-88be-8425c124336f.JPG)

$ sudo service systemd-resolved restart

$ systemd-resolve –status

![Knipsel3](https://user-images.githubusercontent.com/56309894/110615476-c29a4d80-8193-11eb-8a06-6f5c1a364653.JPG)

![Knipsel4](https://user-images.githubusercontent.com/56309894/110615493-c62dd480-8193-11eb-8cea-32855f4fa1e3.JPG)

$ sudo systemctl restart bind9

$ sudo nano /etc/bind/named.conf.local

![Knipsel5](https://user-images.githubusercontent.com/56309894/110615510-c9c15b80-8193-11eb-9798-11e53caf5b25.JPG)

$ sudo systemctl restart bind9

$ sudo cp /etc/bind/db.local /etc/bind/test-lh

$ sudo nano /etc/bind/test-lh

![Knipsel6](https://user-images.githubusercontent.com/56309894/110615520-ccbc4c00-8193-11eb-801e-3bb34ac8e010.JPG)

$ sudo chmod 644 /etc/bind/test-lh

$ sudo systemctl restart bind9

$ /etc/init.d/named restart

$ nslookup ubuntu-server.test-lh

![Knipsel7](https://user-images.githubusercontent.com/56309894/110615532-cfb73c80-8193-11eb-8586-6e00b47be370.JPG)

$ dig @10.0.2.10 test-lh axfr

![Knipsel8](https://user-images.githubusercontent.com/56309894/110615547-d34ac380-8193-11eb-9283-4440776d2250.JPG)

## Don’t allow zonetransfers:

https://www.cyberciti.biz/tips/howto-restrict-unauthorized-zone-transfers-dns-bind.html


$ sudo nano /etc/bind/named.conf.local

![Knipsel9](https://user-images.githubusercontent.com/56309894/110615561-d776e100-8193-11eb-9d3d-8bcf3e7a2d36.JPG)

$ sudo systemctl restart bind9

$ /etc/init.d/named restart


$ dig @10.0.2.10 test-lh axfr

![Knipsel10](https://user-images.githubusercontent.com/56309894/110615576-da71d180-8193-11eb-8572-ae9d2cb518b1.JPG)