# Instalación manual del Agente de SSM en instancias del servidor Debian

[[**PDF](https://docs.aws.amazon.com/pdfs/systems-manager/latest/userguide/systems-manager-ug.pdf#agent-install-deb)](https://docs.aws.amazon.com/pdfs/systems-manager/latest/userguide/systems-manager-ug.pdf#agent-install-deb)[[RSS](https://docs.aws.amazon.com/systems-manager/latest/userguide/aws-systems-manager-user-guide-updates.rss)](https://docs.aws.amazon.com/systems-manager/latest/userguide/aws-systems-manager-user-guide-updates.rss)**

Las imágenes de máquina de Amazon (AMI) para el servidor Debian que proporciona AWS no vienen con el agente de AWS Systems Manager (agente de SSM) preinstalado de forma predeterminada. Para obtener una lista de las AMI administradas por AWS en las que el agente puede estar preinstalado, consulte [[Imágenes de máquinas de Amazon (AMI) con el agente de SSM preinstalado](https://docs.aws.amazon.com/systems-manager/latest/userguide/ami-preinstalled-agent.html)](https://docs.aws.amazon.com/systems-manager/latest/userguide/ami-preinstalled-agent.html) .

Utilice la información de esta sección como ayuda para instalar o reinstalar manualmente el Agente de SSM en una instancia del servidor Debian.

### Antes de que empieces

Antes de instalar el Agente de SSM en una instancia del servidor Debian, tenga en cuenta lo siguiente:

- Para obtener información importante que se aplica a la instalación del Agente de SSM en todos los sistemas operativos basados en Linux, consulte [[Instalación manual del Agente de SSM en instancias EC2 para Linux](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-manual-agent-install.html)](https://docs.aws.amazon.com/systems-manager/latest/userguide/sysman-manual-agent-install.html) .

### Temas

- [[Comandos de instalación rápida para el Agente de SSM en el servidor Debian](https://docs.aws.amazon.com/systems-manager/latest/userguide/agent-install-deb.html#quick-install-debian)](https://docs.aws.amazon.com/systems-manager/latest/userguide/agent-install-deb.html#quick-install-debian)
- [[Cree comandos de instalación de agentes personalizados para Debian Server en su región](https://docs.aws.amazon.com/systems-manager/latest/userguide/agent-install-deb.html#custom-url-debian)](https://docs.aws.amazon.com/systems-manager/latest/userguide/agent-install-deb.html#custom-url-debian)

## **Comandos de instalación rápida para el Agente de SSM en el servidor Debian**

Utilice los siguientes pasos para instalar manualmente el Agente de SSM en una sola instancia. Este procedimiento utiliza archivos de instalación disponibles globalmente.

**Para instalar el Agente de SSM en el servidor Debian**
1. Conéctese a su instancia del servidor Debian utilizando su método preferido, como SSH.
2. Ejecute el siguiente comando para crear un directorio temporal en la instancia.

`mkdir /tmp/ssm`
3. Ejecute el siguiente comando para cambiar al directorio temporal.

`cd /tmp/ssm`
4. Copie el comando para la arquitectura de su instancia y ejecútelo en la instancia.
**Nota**
Aunque las URL de los siguientes comandos incluyen un `ec2-downloads-windows`directorio, estos son los archivos de instalación global correctos para Debian Server.
Para Debian Server 8, solo se admite la arquitectura x86_64.instancias x86_64

`wget https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/debian_amd64/amazon-ssm-agent.deb`Instancias ARM64

`wget https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/debian_arm64/amazon-ssm-agent.deb`
5. Ejecute el siguiente comando.

`sudo dpkg -i amazon-ssm-agent.deb`
6. (Recomendado) Ejecute el siguiente comando para verificar que el agente se está ejecutando.

`sudo systemctl status amazon-ssm-agent`
En la mayoría de los casos, el comando informa que el agente se está ejecutando, como se muestra en el siguiente ejemplo.

`● amazon-ssm-agent.servicio - amazon-ssm-agent
   Cargado: cargado (/lib/systemd/system/amazon-ssm-agent.service; habilitado; proveedor
   Activo: activo (en ejecución) desde el martes 2022-04-19 16:25:03 UTC; hace 4s
 PID principal: 628 (amazon-ssm-agen)
   CGroup: /system.slice/amazon-ssm-agent.service
           ├─628 /usr/bin/amazon-ssm-agente
           └─650 /usr/bin/ssm-agente-trabajador
            --truncado--`
En casos excepcionales, el comando informa que el agente está instalado pero no se está ejecutando, como se muestra en el siguiente ejemplo.

`● amazon-ssm-agent.servicio - amazon-ssm-agent
   Cargado: cargado (/lib/systemd/system/amazon-ssm-agent.service; habilitado; proveedor
   Activo: inactivo (muerto) desde el martes 2022-04-19 16:26:30 UTC; hace 5s
 PID principal: 628 (código=salido, estado=0/ÉXITO)
            --truncado--`
Para activar el agente en estos casos, ejecute los siguientes comandos.

`sudo systemctl enable amazon-ssm-agent`

`sudo systemctl start amazon-ssm-agent`

## **Cree comandos de instalación de agentes personalizados para Debian Server en su región**

Cuando instala el Agente de SSM en varias instancias mediante un script o una plantilla, le recomendamos que utilice archivos de instalación almacenados en la región de AWS en la que está trabajando.

Para los siguientes comandos, proporcionamos ejemplos que utilizan un depósito de S3 de acceso público en la región EE.UU. Este (Ohio) ( `us-east-2`).

**Consejo**

También puede reemplazar una URL global en el procedimiento [[Comandos de instalación rápida para el Agente SSM en el servidor Debian](https://docs.aws.amazon.com/systems-manager/latest/userguide/agent-install-deb.html#quick-install-debian)](https://docs.aws.amazon.com/systems-manager/latest/userguide/agent-install-deb.html#quick-install-debian) anteriormente en este tema con una URL regional personalizada que construya.

En el siguiente comando, reemplácelo `*region*` con su propia información. Para obtener una lista de `*region*`los valores admitidos, consulte la columna **Región** en [[Puntos finales de servicio de Systems Manager](https://docs.aws.amazon.com/general/latest/gr/ssm.html#ssm_region)](https://docs.aws.amazon.com/general/latest/gr/ssm.html#ssm_region) en la *Referencia general de Amazon Web Services* .

**Nota**

Para Debian Server 8, solo se admite la arquitectura x86_64.

x86_64

`wget https://s3.*region*.amazonaws.com/amazon-ssm-*region*/latest/debian_amd64/amazon-ssm-agent.deb`

`sudo dpkg -i amazon-ssm-agent.deb`
Vea el siguiente ejemplo.

`wget https://s3.us-east-2.amazonaws.com/amazon-ssm-us-east-2/latest/debian_amd64/amazon-ssm-agent.deb`

`sudo dpkg -i amazon-ssm-agent.deb`ARM64

`wget https://s3.*region*.amazonaws.com/amazon-ssm-*region*/latest/debian_arm64/amazon-ssm-agent.deb`

`sudo dpkg -i amazon-ssm-agent.deb`
Vea el siguiente ejemplo.

`wget https://s3.us-east-2.amazonaws.com/amazon-ssm-us-east-2/latest/debian_arm64/amazon-ssm-agent.deb`

`sudo dpkg -i amazon-ssm-agent.deb`