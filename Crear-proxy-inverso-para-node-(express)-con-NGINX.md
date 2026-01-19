`server {`
    `listen 80;`
    `server_name api.blocktrace.traksoft.co www.api.blocktrace.traksoft.co;`

    `# Redirección para HTTPS`
    `return 301 https://$host$request_uri;`
`}`

`server {`
    `listen 443 ssl;`
    `server_name api.blocktrace.traksoft.co www.api.blocktrace.traksoft.co;`

    `# Rutas a los archivos de certificado y clave privada de Let's Encrypt`
    `ssl_certificate /etc/letsencrypt/live/api.blocktrace.traksoft.co/fullchain.pem;`
    `ssl_certificate_key /etc/letsencrypt/live/api.blocktrace.traksoft.co/privkey.pem;`

    `location / {`
        `proxy_pass http://localhost:puerto_de_tu_aplicacion;`
        `proxy_http_version 1.1;`
        `proxy_set_header Upgrade $http_upgrade;`
        `proxy_set_header Connection 'upgrade';`
        `proxy_set_header Host $host;`
        `proxy_cache_bypass $http_upgrade;`
    `}`
`}`