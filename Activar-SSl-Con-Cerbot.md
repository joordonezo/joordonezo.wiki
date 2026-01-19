https://www.digitalocean.com/community/tutorials/how-to-use-certbot-standalone-mode-to-retrieve-let-s-encrypt-ssl-certificates-on-ubuntu-20-04

**Todo con el servidor NGINX apagado**

sudo apt update
sudo apt install snapd
 sudo snap install core; sudo snap refresh core
 sudo apt remove certbot
  sudo snap install --classic certbot
  sudo ln -s /snap/bin/certbot /usr/bin/certbot
  sudo ufw allow 443
 sudo certbot certonly --standalone -d [[traksoft.co](http://traksoft.co/)](http://traksoft.co/)
  sudo ls /etc/letsencrypt/live/traksoft.co
  sudo nano /etc/letsencrypt/renewal/traksoft.co.conf
”agregar la linea ‘renew_hook = sudo service nginx reload’ sin comilla simple “
  sudo certbot renew --dry-run

**Volver a encender NGINX**

Solo renovar los retificados manual con nginx apagado

sudo certbot renew

## Agregar crontab

si no existe crontab ejecutar ‘sudo apt-get install cron’

crontab -e

seleccionar 1 para nano

agregar la instrucción “0 0 1 * */3 sudo service nginx stop; sudo certbot renew; sudo service nginx start”

reiniciar servicio de crontab
sudo service cron restart