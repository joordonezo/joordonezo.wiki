https://www.youtube.com/watch?v=Gsbqyfe7Scs

[[Crear DNS en hostinger](https://www.notion.so/Crear-DNS-en-hostinger-74f30c7d92ce4b29bccdc3d0f7f586d7?pvs=21)](https://www.notion.so/Crear-DNS-en-hostinger-74f30c7d92ce4b29bccdc3d0f7f586d7?pvs=21)

cd /var/www/
sudo mkdir [[blocktrace.traksoft.co](http://blocktrace.traksoft.co/)](http://[blocktrace.traksoft.co](http://blocktrace.traksoft.co/)/)

cd [blocktrace.traksoft.co](http://blocktrace.traksoft.co/)
sudo mkdir html
cd /etc/nginx/sites-available/
sudo cp [[dev.traksoft.co](http://dev.traksoft.co/)](http://dev.traksoft.co/) [[blocktrace.traksoft.co](http://blocktrace.traksoft.co/)](http://blocktrace.traksoft.co/)

sudo nano [[blocktrace.traksoft.co](http://blocktrace.traksoft.co/)](http://blocktrace.traksoft.co/)

[[Crear sitios con ssl](https://www.notion.so/Crear-sitios-con-ssl-6c34cb552cb047528c68c3bcf185db97?pvs=21)](https://www.notion.so/Crear-sitios-con-ssl-6c34cb552cb047528c68c3bcf185db97?pvs=21)

[[Crear proxy inverso para node (express) con NGINX](https://www.notion.so/Crear-proxy-inverso-para-node-express-con-NGINX-8dc45f08651a49afb294baa699c2f8d4?pvs=21)](https://www.notion.so/Crear-proxy-inverso-para-node-express-con-NGINX-8dc45f08651a49afb294baa699c2f8d4?pvs=21)

“reemplazar contenido del archivo asi”
server {
listen 80;
listen [::]:80;
root /var/www/ [[blocktrace](http://blocktrace.traksoft.co/)](http://blocktrace.traksoft.co/).traksoft.co/html;
index index.html index.htm index.nginx-debian.html;
server_name  [[blocktrace](http://blocktrace.traksoft.co/)](http://blocktrace[.traksoft.co](http://dev.traksoft.co/)/)[.traksoft.co](http://dev.traksoft.co/) [[www.](http://www.dev.traksoft.co/)](http://www.dev.traksoft.co/) [[blocktrace](http://blocktrace.traksoft.co/)](http://blocktrace[.traksoft.co](http://www.dev.traksoft.co/)/)[.traksoft.co](http://www.dev.traksoft.co/);
location / {
try_files $uri $uri/ =404;
}
}
”fin del contenido del archivo”

sudo ln -s /etc/nginx/sites-available/blocktrace.traksoft.co /etc/nginx/sites-enabled/
sudo service nginx reload
cd /var/www/html/
sudo cp [[dev.traksoft.co/html/index.html](http://dev.traksoft.co/html/index.html)](http://dev.traksoft.co/html/index.html) [[blocktrace.traksoft.co/html/](http://blocktrace.traksoft.co/html/)](http://blocktrace.traksoft.co/html/)

[[Crear certificado SSL](https://www.notion.so/Crear-certificado-SSL-b3f147e0906c437ba7c3131e754c0ee6?pvs=21)](https://www.notion.so/Crear-certificado-SSL-b3f147e0906c437ba7c3131e754c0ee6?pvs=21)