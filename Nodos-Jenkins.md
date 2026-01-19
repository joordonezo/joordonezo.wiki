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

<img width="1898" height="940" alt="Untitled (1)" src="https://github.com/user-attachments/assets/886ea756-1190-4d76-9aea-38a112941ee8" />


## crear nodo

<img width="1019" height="921" alt="Untitled (2)" src="https://github.com/user-attachments/assets/4d6a3f67-de8a-4e3e-b2e3-9c6e8bbfb109" />

<img width="1914" height="890" alt="Untitled (3)" src="https://github.com/user-attachments/assets/e64f73e5-dddc-4ac0-b3e0-f392a72bd24a" />


antes de lanzar en agente hay que instalar java desde 

sudo apt update
sudo apt install fontconfig openjdk-17-jre
java -version
openjdk version "17.0.8" 2023-07-18
OpenJDK Runtime Environment (build 17.0.8+7-Debian-1deb12u1)
OpenJDK 64-Bit Server VM (build 17.0.8+7-Debian-1deb12u1, mixed mode, sharing)