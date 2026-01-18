server {
listen 80;
server_name [[test.agrofrut.traksoft.co](http://test.agrofrut.traksoft.co/)](http://test.agrofrut.traksoft.co/) [[www.test.agrofrut.traksoft.co](http://www.test.agrofrut.traksoft.co/)](http://www.test.agrofrut.traksoft.co/);

```
# Redirección para HTTPS
return 301 https://$host$request_uri;

```

}

server {
listen 443 ssl;
server_name [[test.agrofrut.traksoft.co](http://test.agrofrut.traksoft.co/)](http://test.agrofrut.traksoft.co/) [[www.test.agrofrut.traksoft.co](http://www.test.agrofrut.traksoft.co/)](http://www.test.agrofrut.traksoft.co/);

```
# Rutas a los archivos de certificado y clave privada de Let's Encrypt
ssl_certificate /etc/letsencrypt/live/test.agrofrut.traksoft.co/fullchain.pem;
ssl_certificate_key /etc/letsencrypt/live/test.agrofrut.traksoft.co/privkey.pem;

location / {
    proxy_pass <http://localhost:3000>;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
}

```

}