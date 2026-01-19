## crear RSA public key

sugerida es esta

ssh-keygen -t rsa -b 4096 -C “your_email@example.com”

/ruta/de/salida/de/la/rsaSSH

passphrase es opcional

esta cómo segunda opción
sudo ssh-keygen -t rsa

agregar nombre como
/home/admin/.ssh/AgrofrutSSH
agregar passphrase ‘jorge’

## ver la llave privada

llave privada es la que rsaSSH
llave publica es rsaSSH.pub

### Autorizar la .pub en el servidor remoto

copiar el contenido de [[rsaSSH.pub](http://rsassh.pub/)](http://rsaSSH.pub) en authorized_keys del servidor remoto en una nueva linea

probar conexión ssh

chmod 400 rsaSSH

ssh -i rsaSSH usuario@ip_de_servidor

desde ‘usar la primera si el pub. para jenkins
sudo cat /home/admin/.ssh/authorized_keys AgrofrutSSH

Agregar la llave publica a las autorizadas

sudo cat /home/admin/.ssh/authorized_keys AgrofrutSSH.pub

y pegar el contenido en una nueva linea del archivo
nano /home/admin/.ssh/authorized_keys

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/917ef5a9-c644-4cde-9dd2-27121508d055/2d8fd096-c85f-4625-9760-f1a655440ce8/Untitled.png)

## crear nodo

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/917ef5a9-c644-4cde-9dd2-27121508d055/fcb6bc87-b386-4313-86e2-a3bcff337861/Untitled.png)

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/917ef5a9-c644-4cde-9dd2-27121508d055/db1b9224-9453-4d46-95cf-8ae8bb16049f/Untitled.png)

antes de lanzar en agente hay que instalar java desde 

sudo apt update
sudo apt install fontconfig openjdk-17-jre
java -version
openjdk version "17.0.8" 2023-07-18
OpenJDK Runtime Environment (build 17.0.8+7-Debian-1deb12u1)
OpenJDK 64-Bit Server VM (build 17.0.8+7-Debian-1deb12u1, mixed mode, sharing)