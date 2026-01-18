3  sudo apt update
6  sudo apt install nginx
7  sudo ufw app list
8  sudo useradd -u 0 -o -g 0 traksoft
9  sudo passwd traksoft
10  sudo mkdir /home/traksoft
11  sudo usermod --shell /bin/bash --home /home/traksoft traksoft
12  sudo chown -R traksoft:root /home/traksoft
13  cp /etc/skel/.* /home/traksoft/
14  sudo cp /etc/skel/.* /home/traksoft/
15  sudo ufw app list
16  sudo ufw enable
17  sudo apt-get install ufw
18  sudo ufw app list
19  sudo ufw allow 'Nginx HTTP'
20  sudo ufw status
21  sudo ufw enable
22  sudo ufw allow 'Nginx HTTP'
23  sudo ufw status
24  systemctl status nginx
25  ip addr show eth0 | grep inet | awk '{ print $2; }' | sed 's/\/.$//'
26  ls
27  cd /
28  ls
29  cd var/www
30  ls
31  sudo traksoft
32  sudo -s traksoft
33  sudo mkdir -p /var/www/traksoft.co/html
34  sudo chown -R $USER:$USER /var/www/traksoft.co/html
35  sudo chmod -R 755 /var/www/traksoft
36  sudo chmod -R 755 /var/www/traksoft.co
37  nano /var/www/traksoft.co/html/index.html
38  sudo nano /etc/nginx/sites-available/traksoft.co
39  sudo ln -s /etc/nginx/sites-available/traksoft.co /etc/nginx/sites-enabled/
40  sudo nano /etc/nginx/nginx.conf
41  sudo nginx -t
42  sudo systemctl restart nginx
43  ls
44  cd html/
45  ls
46  nano index.nginx-debian.html
47  ip addr show eth0 | grep inet | awk '{ print $2; }' | sed 's/\/.$//'