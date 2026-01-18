Especial para angular

```
server {
    listen 80;
    listen [::]:80;
    server_name blocktrace.traksoft.co www.blocktrace.traksoft.co;

    # Redireccionar todas las solicitudes HTTP a HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name blocktrace.traksoft.co www.blocktrace.traksoft.co;

    # Rutas a los archivos de certificado y clave privada de Let's Encrypt
    ssl_certificate /etc/letsencrypt/live/blocktrace.traksoft.co/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/blocktrace.traksoft.co/privkey.pem;

    root /var/www/blocktrace.traksoft.co/html;
    index index.html index.htm index.nginx-debian.html;

    location / {
        try_files $uri $uri/ /index.html;
        add_header Access-Control-Allow-Origin *;
    }

    server_tokens off;
}

```

resto de webs

```
server {
listen 80;
listen [::]:80;
server_name [traksoft.co](http://traksoft.co/) [www.traksoft.co](http://www.traksoft.co/);

# Redireccionar todas las solicitudes HTTP a HTTPS
return 301 https://$host$request_uri;
}

server {
listen 443 ssl;
listen [::]:443 ssl;
server_name [traksoft.co](http://traksoft.co/) [www.traksoft.co](http://www.traksoft.co/);
# Rutas a los archivos de certificado y clave privada de Let's Encrypt
ssl_certificate /etc/letsencrypt/live/traksoft.co/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/traksoft.co/privkey.pem;

root /var/www/traksoft.co/html;
index index.html index.htm index.nginx-debian.html;

location / {
    try_files $uri $uri/ =404;
}

}
```