webs visitadas

https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11

[[https://www.linuxenespañol.com/tutoriales/crear-usuario-con-privilegios-de-root-en-linux/](https://www.xn--linuxenespaol-skb.com/tutoriales/crear-usuario-con-privilegios-de-root-en-linux/)](https://www.xn--linuxenespaol-skb.com/tutoriales/crear-usuario-con-privilegios-de-root-en-linux/)

https://dev.to/delightfullynerdy/bash-ufw-command-not-found-ubuntu-18-04-1agh

[https://serverspace.io/support/help/osnovnye-komandy-ufw/#:~:text=If you get a Status,all ports on the server](https://serverspace.io/support/help/osnovnye-komandy-ufw/#:~:text=If%20you%20get%20a%20Status,all%20ports%20on%20the%20server).

https://www.hostinger.co/tutoriales/dominio-dns

https://dnschecker.org/#A/traksoft.co

AWS

https://www.youtube.com/watch?v=wBj-RvMHaa4

https://www.youtube.com/watch?v=L-kLZJPJD5M

UFW

https://www.digitalocean.com/community/tutorials/como-configurar-un-firewall-con-ufw-en-ubuntu-18-04-es

contenido de las webs

### **// Tutorial //**

# **Cómo instalar Nginx en Debian 11**

Publicado el 19 de julio de 2022 · Actualizado el 19 de julio de 2022

- [**[Debian 11](https://www.digitalocean.com/community/tags/debian-11)**](https://www.digitalocean.com/community/tags/debian-11)
- [**[Nginx](https://www.digitalocean.com/community/tags/nginx)**](https://www.digitalocean.com/community/tags/nginx)

![](https://www.digitalocean.com/_next/static/media/default-avatar.14b0d31d.jpeg)

**Por [[Kong Yang](https://www.digitalocean.com/community/users/driftingnavysnorkler)](https://www.digitalocean.com/community/users/driftingnavysnorkler) , [[Kathleen Juell](https://www.digitalocean.com/community/users/katjuell)](https://www.digitalocean.com/community/users/katjuell) y [[Erika](https://www.digitalocean.com/community/users/erikaheidi)](https://www.digitalocean.com/community/users/erikaheidi) Heidi**

![](https://www.digitalocean.com/_next/static/media/intro-to-cloud.d49bc5f7.jpeg)

**¿ No usa Debian 11 ?Elija una versión o distribución diferente.**

**Debian 11**

### [[Introducción](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#introduction)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#introduction)

[[Nginx](https://nginx.org/)](https://nginx.org/) es un servidor web gratuito y de código abierto que se utiliza para alojar sitios web y aplicaciones de todos los tamaños. El software es conocido por su bajo impacto en los recursos de memoria, alta escalabilidad y su arquitectura modular basada en eventos que puede ofrecer un rendimiento seguro y predecible. Más que un simple servidor web, Nginx también funciona como un equilibrador de carga, un caché HTTP y un proxy inverso.

En esta guía, instalará Nginx en un servidor Debian 11, ajustará la configuración del firewall y aprenderá a administrar algunos procesos de Nginx.

## [[requisitos previos](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#prerequisites)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#prerequisites)

Antes de comenzar esta guía, debe tener un usuario no root normal con privilegios sudo configurado en su servidor. También debe tener un firewall activo. Puede aprender a configurar esto siguiendo nuestra [[guía de configuración inicial del servidor para Debian 11](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-debian-11)](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-debian-11) .

Si desea completar los últimos pasos de este tutorial, necesitará un nombre de dominio registrado. Para obtener más información sobre cómo configurar un nombre de dominio con DigitalOcean, consulte nuestra [[introducción a DigitalOcean DNS](https://www.digitalocean.com/docs/networking/dns/)](https://www.digitalocean.com/docs/networking/dns/) .

## [[Paso 1: instalación de Nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-1-installing-nginx)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-1-installing-nginx)

Nginx está disponible en los repositorios de software predeterminados de Debian, lo que permite instalarlo desde las herramientas de administración de paquetes convencionales.

Primero actualice su índice de paquetes local para reflejar los últimos cambios ascendentes:

```
sudo apt update

```

Copiar

Luego, instale el `nginx`paquete:

```
sudo apt install nginx

```

Copiar

Confirme la instalación, ingresando `Y`, luego presione `Enter`para continuar. `apt`luego instalará Nginx y cualquier dependencia requerida en su servidor.

## [[Paso 2: ajustar el cortafuegos](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-2-adjusting-the-firewall)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-2-adjusting-the-firewall)

Antes de probar Nginx, es necesario modificar la configuración del firewall para permitir el acceso externo a los puertos web predeterminados. Suponiendo que siguió las instrucciones de los requisitos previos, debe tener un firewall UFW configurado para restringir el acceso a su servidor.

Durante la instalación, Nginx se registra con UFW para proporcionar algunos perfiles de aplicación que se pueden usar para habilitar o deshabilitar el acceso a Nginx a través del firewall.

Enumere los `ufw`perfiles de aplicación escribiendo:

```
sudo ufw app list

```

Copiar

Debería obtener una lista de los perfiles de aplicación:

```
Output
Available applications:
...
  Nginx Full
  Nginx HTTP
  Nginx HTTPs
  OpenSSH
…
```

De la salida, hay tres perfiles disponibles para Nginx:

- **Nginx Full**`80443`
    
    : este perfil abre tanto el puerto
    
    (tráfico web normal y sin cifrar) como el puerto
    
    (tráfico cifrado con TLS/SSL)
    
- **Nginx HTTP**`80`
    
    : este perfil abre solo el puerto
    
    (tráfico web normal y sin cifrar)
    
- **Nginx HTTPS**`443`
    
    : este perfil abre solo el puerto
    
    (tráfico encriptado TLS/SSL)
    

Se recomienda que habilite el perfil más restrictivo que seguirá permitiendo el tráfico que ha configurado. Dado que aún no ha configurado TLS/SSL para su servidor en esta guía, solo deberá permitir el tráfico para HTTP en el puerto `80`.

Puede habilitar esto escribiendo:

```
sudo ufw allow 'Nginx HTTP'

```

Copiar

Puede verificar el cambio escribiendo:

```
sudo ufw status

```

Copiar

El resultado indica qué tráfico HTTP está permitido:

```
Output
Status: active
To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere
Nginx HTTP                 ALLOW       Anywhere
OpenSSH (v6)               ALLOW       Anywhere (v6)
Nginx HTTP (v6)            ALLOW       Anywhere (v6)
```

## [[Paso 3: Comprobación de su servidor web](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-3-checking-your-web-server)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-3-checking-your-web-server)

Al final del proceso de instalación, Debian 11 inicia Nginx. El servidor web ya debería estar en funcionamiento.

Puede consultar con el `systemd`sistema de inicio para asegurarse de que el servicio se está ejecutando escribiendo:

```
systemctl status nginx

```

Copiar

```
Output
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; vendor preset: enabled)
     Active: active (running) since Tue 2022-07-12 20:59:20 UTC; 17h ago
       Docs: man:nginx(8)
   Main PID: 2887 (nginx)
      Tasks: 2 (limit: 1132)
     Memory: 4.2M
        CPU: 81ms
     CGroup: /system.slice/nginx.service
             ├─2887 nginx: master process /usr/sbin/nginx -g daemon on; master_process on;
             └─2890 nginx: worker process
```

Este resultado revela que el servicio se ha iniciado correctamente. Sin embargo, la mejor manera de probar esto es solicitar una página de Nginx.

Puede acceder a la página de destino predeterminada de Nginx para confirmar que el software se está ejecutando correctamente navegando a la dirección IP de su servidor. Si no conoce la dirección IP de su servidor, puede escribir esto en el símbolo del sistema de su servidor:

```
ip addr show eth0 | grep inet | awk '{ print $2; }' | sed 's/\/.*$//'

```

Copiar

Recibirá unas pocas líneas. Puede probar cada uno en su navegador web para ver si funcionan.

Cuando tenga la dirección IP de su servidor, ingrésela en la barra de direcciones de su navegador:

```
http://your_server_ip
```

La página de destino predeterminada de Nginx debería aparecer en su navegador web:

![](https://assets.digitalocean.com/articles/nginx_1604/default_page.png)

Esta página se incluye con Nginx para mostrarle que el servidor se está ejecutando correctamente.

## [[Paso 4: administrar el proceso de Nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-4-managing-the-nginx-process)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-4-managing-the-nginx-process)

Ahora que tiene su servidor web en funcionamiento, puede revisar algunos comandos básicos de administración.

Para detener su servidor web, escriba:

```
sudo systemctl stop nginx

```

Copiar

Para iniciar el servidor web cuando está detenido, escriba:

```
sudo systemctl start nginx

```

Copiar

Para detener y volver a iniciar el servicio, escriba:

```
sudo systemctl restart nginx

```

Copiar

Si está realizando cambios de configuración, Nginx a menudo puede volver a cargar sin perder las conexiones. Para hacer esto, escriba:

```
sudo systemctl reload nginx

```

Copiar

De forma predeterminada, Nginx está configurado para iniciarse automáticamente cuando se inicia el servidor. Si esto no es lo que desea, puede desactivar este comportamiento escribiendo:

```
sudo systemctl disable nginx

```

Copiar

Para volver a habilitar el servicio para que se inicie en el arranque, puede escribir:

```
sudo systemctl enable nginx

```

Copiar

## [[Paso 5: configuración de bloques de servidor (opcional)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-5-setting-up-server-blocks-optional)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-5-setting-up-server-blocks-optional)

Al usar el servidor web Nginx, *los bloques de servidor* (similares a los hosts virtuales en Apache) se pueden usar para encapsular los detalles de configuración y alojar más de un dominio en un solo servidor. Los siguientes ejemplos usan `your_domain`, pero debe reemplazarlo con su nombre de dominio real.

Nginx en Debian 11 tiene un bloque de servidor habilitado de forma predeterminada que está configurado para servir documentos desde un directorio en `/var/www/html`. Si bien esto funciona bien para un solo sitio, puede volverse inmanejable si aloja varios sitios. En lugar de modificar `/var/www/html`, cree una estructura de directorio dentro `/var/www`del `your_domain`sitio web y déjelo `/var/www/html`como el directorio predeterminado que se atenderá si la solicitud de un cliente no coincide con ningún otro sitio.

Cree el directorio de `your_domain`la siguiente manera, usando la `-p`bandera para crear los directorios principales necesarios:

```
sudo mkdir -p /var/www/your_domain/html

```

Copiar

A continuación, asigne la propiedad del directorio con la `$USER`variable de entorno, que debe hacer referencia a su usuario actual del sistema:

```
sudo chown -R $USER:$USER /var/www/your_domain/html

```

Copiar

Los permisos de su raíz web deberían ser correctos si no ha modificado su `umask`valor, pero puede asegurarse escribiendo:

```
sudo chmod -R 755 /var/www/your_domain
```

Copiar

A continuación, cree una `index.html`página de muestra `nano`con su editor de texto preferido:

```
nano /var/www/your_domain/html/index.html

```

Copiar

En el interior, agregue el siguiente código HTML de muestra:

/var/www/tu_dominio/html/index.html

```
<html>
    <head>
        <title>Welcome toyour_domain</title>
    </head>
    <body>
        <h1>Success! Your Nginx server is successfully configured for <em>your_domain</em>. </h1>
<p>This is a sample page.</p>
    </body>
</html>
```

Guarde y cierre el archivo cuando haya terminado. Puede `nano`hacer esto presionando `CTRL + X`, luego `Y`cuando se le indique y luego `ENTER`.

Para que Nginx sirva este contenido, debe crear un bloque de servidor con las directivas correctas que apunten a su raíz web personalizada. En lugar de modificar el archivo de configuración predeterminado directamente, cree uno nuevo en :`/etc/nginx/sites-available/your_domain`

```
sudo nano /etc/nginx/sites-available/your_domain
```

Copiar

Agregue el siguiente bloque de configuración, que es similar al predeterminado, pero actualizado para su nuevo directorio y nombre de dominio:

/etc/nginx/sitios-disponibles/su_dominio

```
server {
        listen 80;
        listen [::]:80;
        root /var/www/your_domain/html;
        index index.html index.htm index.nginx-debian.html;
        server_nameyour_domain www.your_domain;
        location / {
                try_files $uri $uri/ =404;
        }
}
```

Observe la `root`configuración actualizada de su nuevo directorio y de `server_name`su nombre de dominio. Recuerde reemplazar `your_domain`con su nombre de dominio real aquí.

Luego, habilite este bloque de servidor creando un enlace simbólico a su archivo de configuración personalizado dentro del `sites-enabled`directorio, del cual Nginx lee durante el inicio:

```
sudo ln -s /etc/nginx/sites-available/your_domain /etc/nginx/sites-enabled/

```

Copiar

Su servidor ahora tiene dos bloques de servidor habilitados y configurados para responder a solicitudes basadas en sus directivas `listen`y `server_name`(puede leer más sobre cómo Nginx procesa estas directivas [[aquí](https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms)](https://www.digitalocean.com/community/tutorials/understanding-nginx-server-and-location-block-selection-algorithms) ):

- `your_domainyour_domainwww.your_domain`
    
    : Responderá a las solicitudes de
    
    y .
    
- `default80`
    
    : Responderá a cualquier solicitud en el puerto
    
    que no coincida con los otros dos bloques.
    

Para evitar un posible problema de memoria del cubo de hash que puede surgir al agregar nombres de servidor adicionales a su configuración, es necesario ajustar un solo valor en el `/etc/nginx/nginx.conf`archivo. Abre el archivo:

```
sudo nano /etc/nginx/nginx.conf

```

Copiar

Busque la `server_names_hash_bucket_size`directiva y elimine el `#`símbolo para descomentar la línea:

/etc/nginx/nginx.conf

```
...
http {
    ...
    server_names_hash_bucket_size 64;
    ...
}
...
```

Guarde y cierre el archivo cuando haya terminado.

A continuación, pruebe para asegurarse de que no haya errores de sintaxis en ninguno de sus archivos Nginx:

```
sudo nginx -t

```

Copiar

Si no hay ningún problema, el siguiente es el resultado:

```
Output
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

Una vez que pase su prueba de configuración, reinicie Nginx para habilitar sus cambios:

```
sudo systemctl restart nginx

```

Copiar

Nginx ahora debería estar sirviendo su nombre de dominio. Puede probar esto navegando a . El HTML personalizado que creó en la carpeta debe representarse aquí:`http://your_domain/var/www/your_domain/html/index.html`

![](https://assets.digitalocean.com/articles/nginx_debian10/nginx_serverblock.png)

## [[Paso 6: familiarizarse con los archivos y directorios importantes de Nginx](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-6-getting-familiar-with-important-nginx-files-and-directories)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#step-6-getting-familiar-with-important-nginx-files-and-directories)

Ahora que sabe cómo administrar el servicio Nginx, puede tomarse un tiempo para familiarizarse con algunos directorios y archivos importantes.

### [[Contenido](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#content)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#content)

- `/var/www/html/var/www/html`
    
    : el contenido web real, que de forma predeterminada solo consta de la página Nginx predeterminada que vio anteriormente, se sirve fuera del
    
    directorio. Esto se puede cambiar modificando los archivos de configuración de Nginx.
    

### [[Configuración del servidor](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#server-configuration)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#server-configuration)

- `/etc/nginx`
    
    : El directorio de configuración de Nginx. Todos los archivos de configuración de Nginx residen aquí.
    
- `/etc/nginx/nginx.conf`
    
    : El archivo de configuración principal de Nginx. Esto se puede modificar para realizar cambios en la configuración global de Nginx.
    
- `/etc/nginx/sites-available/sites-enabled`
    
    : El directorio donde se pueden almacenar los bloques del servidor por sitio. Nginx no usará los archivos de configuración que se encuentran en este directorio a menos que estén vinculados al
    
    directorio. Por lo general, toda la configuración del bloque del servidor se realiza en este directorio y luego se habilita vinculando al otro directorio.
    
- `/etc/nginx/sites-enabled/sites-available`
    
    : el directorio donde se almacenan los bloques de servidor habilitados por sitio. Por lo general, estos se crean vinculando a los archivos de configuración que se encuentran en el
    
    directorio.
    
- `/etc/nginx/snippets`
    
    : este directorio contiene fragmentos de configuración que se pueden incluir en otro lugar de la configuración de Nginx. Los segmentos de configuración potencialmente repetibles son buenos candidatos para la refactorización en fragmentos.
    

### [[Registros del servidor](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#server-logs)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#server-logs)

- `/var/log/nginx/access.log`
    
    : Cada solicitud a su servidor web se registra en este archivo de registro a menos que Nginx esté configurado para hacer lo contrario.
    
- `/var/log/nginx/error.log`
    
    : Cualquier error de Nginx se registrará en este registro.
    

## [[Conclusión](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#conclusion)](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-debian-11#conclusion)

Ahora que tiene su servidor web instalado, tiene muchas opciones para el tipo de contenido que puede servir y las tecnologías que puede usar para crear una experiencia más rica para sus usuarios.

### **Crear usuario con privilegios de root en Linux**January 13, 2021 3:13 PM

1 minuto de lectura

En este post mostramos varios métodos existentes para crear un **nuevo usuario** con privilegios de root en Linux. Basta con seguir los pasos para crear un usuario root en ubuntu o debian (eliminando el comando sudo).

**Tabla de contenidos [[[Ocultar](https://www.xn--linuxenespaol-skb.com/tutoriales/crear-usuario-con-privilegios-de-root-en-linux/#)](https://www.xn--linuxenespaol-skb.com/tutoriales/crear-usuario-con-privilegios-de-root-en-linux/#)]**

- 
- 
- 

## **Método rápido**

Se trata de crearlo de golpe añadiéndolo al grupo desde el propio comando useradd.

### **Comando añadir usuario**

```
sudo useradd -u 0 -o -g 0 nombreusuario
```

### **Comando establecer contraseña:**

```
sudo passwd nombreusuario

```

### **Comandos crear home usuario**

```
sudo mkdir /home/nombreusuario
sudo usermod --shell /bin/bash --home /home/nombreusuario nombreusuario
sudo chown -R nombreusuario:root /home/nombreusuario
cp /etc/skel/.* /home/nombreusuario/
```

Este método hay veces que no va del todo bien ya que no crea la carpeta home personal y hay problemas con el historial bash en algunos VPS.

## **Método típico**

Es mas largo, pero es el que se usa siempre.

### **Comando añadir usuario**

```
sudo adduser nombreusuario
```

```
sudo /usr/sbin/visudo
```

En este fichero, añadimos después de la línea donde pone ‘root’, el nombre de nuestro usuario, con las líneas de ALL iguales.

```
# User privilege specification
root            ALL=(ALL:ALL) ALL
nombreusuario	ALL=(ALL:ALL) ALL
```

## **Cómo eliminar un usuario**

Si nos hubiésemos equivocado, podemos **eliminar** el usuario:

```
sudo userdel nombreusuario
```

O también cambiar la contraseña:

```
sudo passwd nombreusuario
```

Ahora ya nos podremos loguear con el nuevo usuario.

### bash: ufw: comando no encontrado (ubuntu 18.04)

**UFW** - Cortafuegos sin complicaciones

Tenga en cuenta que este tutorial se usa para configurar el ufw para un servidor ubuntu 18.04

1. Verifique si ufw está instalado o habilitado escribiendo el siguiente comando:`sudo ufw enable`
2. Si el error persiste, instale ufw escribiendo:
    
    `sudo apt-get install ufw`
    
3. Verifique el estado de ufw escribiendo:`sudo ufw status`

4. Si el estado muestra el tipo inactivo:`sudo ufw enable`

**NB** : después de activar ufw, asegúrese de que ssh esté habilitado para permitirle acceder a su servidor a través de ssh.