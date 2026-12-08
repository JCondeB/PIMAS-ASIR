# PIMAS · Entrega 5

Seguridad, bastionado y verificación de la infraestructura

Asesoría Tajo Gestión, S. L. · Empresa ficticia en Talavera de la Reina

Alumno: Jesús Conde · Fecha prevista de entrega: 9 de diciembre de 2026

Estado: Implementación y validación técnica completadas.

## 1. Contexto y objetivos

Esta fase continúa la infraestructura implementada en la Entrega 4: OPNsense, Ubuntu Server, Apache, PHP, GLPI, MariaDB y Samba. Se mantienen las redes 192.168.10.0/24 (usuarios) y 192.168.20.0/24 (servidores). Durante esta entrega se han aplicado medidas de protección de las comunicaciones y los documentos, restricción de accesos, bastionado, copias de seguridad y recuperación de datos. Asimismo, se han incorporado las observaciones de la profesora y los requisitos adicionales de VPN e IDS/IPS.

## 2. Organización documental y permisos de Samba

Se mantienen los recursos compartidos General y Confidencial y se incorporan Fiscal y Laboral. Dirección dispone de acceso a las cuatro carpetas, mientras que los empleados tienen acceso a General y a su departamento correspondiente. Los permisos se han verificado mediante cuentas y documentos ficticios.

### CAPTURA E5-01 — Comprobación de la estructura documental inicial de Samba

![E5-01](imagenes/entrega5/E5-01.jpg)

Se comprueba la estructura documental de la Entrega 4: General, asociada al grupo «empleados», y Confidencial, al grupo «direccion». Ambas carpetas pertenecen a root y tienen permisos 2770. Esta organización todavía no contempla la separación fiscal y laboral prevista en el diseño inicial.

### CAPTURA E5-02 — Grupos y cuentas de Samba existentes

![E5-02](imagenes/entrega5/E5-02.jpg)

Mediante getent group y pdbedit -L se identifican los grupos «empleados» y «direccion», así como las cuentas «empleado1» y «direccion1» registradas en Samba. Se confirma que aún no existen los grupos fiscal y laboral.

### CAPTURA E5-03 — Creación de grupos departamentales y asignación de dirección

![E5-03](imagenes/entrega5/E5-03.jpg)

Se crean los grupos «fiscal» y «laboral» mediante groupadd y se incorpora la cuenta «direccion1» a ambos mediante usermod -aG, conservando sus pertenencias anteriores. Así se permite que el personal de dirección acceda a la documentación de ambos departamentos.

### CAPTURA E5-04 — Creación y registro de usuarios departamentales

![E5-04](imagenes/entrega5/E5-04.jpg)

Se crean las cuentas «fiscal1» y «laboral1», asignándolas al grupo común «empleados» y a sus respectivos grupos departamentales. Se restringe el acceso interactivo mediante /usr/sbin/nologin. Los comandos id y pdbedit -L confirman las pertenencias y el registro de ambas cuentas en Samba.

### CAPTURA E5-05 — Estructura de carpetas y permisos

![E5-05](imagenes/entrega5/E5-05.jpg)

Se crean los directorios fiscal y laboral en /srv/samba/, asignando a cada uno su grupo departamental y permisos 2770. Estos permisos restringen el acceso al propietario y al grupo, y el bit setgid hace que los nuevos archivos y subdirectorios hereden el grupo correspondiente. Se mantienen General y Confidencial con sus permisos originales.

### CAPTURA E5-06 — Configuración de recursos compartidos y validación de Samba

![E5-06](imagenes/entrega5/E5-06.jpg)

Se incorporan los recursos compartidos Fiscal y Laboral al archivo /etc/samba/smb.conf, restringiendo el acceso mediante valid users y estableciendo máscaras de creación de archivos y directorios. Se comprueba la configuración mediante testparm -s, conservando los recursos anteriores.

### CAPTURA E5-07 — Reinicio y comprobación del servicio Samba

![E5-07](imagenes/entrega5/E5-07.jpg)

Tras aplicar la nueva configuración, se reinicia el servicio Samba y se comprueba que permanece activo y preparado para recibir conexiones.

### CAPTURA E5-08 — Acceso fiscal autorizado (P-08)

![E5-08](imagenes/entrega5/E5-08.jpg)

Se verifica la autenticación del usuario «fiscal1» y sus permisos de escritura en el recurso Fiscal mediante la creación de un archivo de prueba desde Windows 11.

### CAPTURA E5-09 — Acceso laboral denegado al usuario fiscal (P-08)

![E5-09](imagenes/entrega5/E5-09.jpg)

Se comprueba que el usuario «fiscal1» no puede acceder al recurso compartido Laboral. El resultado confirma la separación de permisos entre ambos departamentos.

### CAPTURA E5-10 — Acceso laboral autorizado (P-09)

![E5-10](imagenes/entrega5/E5-10.jpg)

Se verifica el acceso del usuario «laboral1» al recurso compartido Laboral y sus permisos de escritura mediante la creación de un archivo de prueba desde Windows 11.

### CAPTURA E5-11 — Acceso fiscal denegado al usuario laboral (P-09)

Se comprueba que el usuario «laboral1» no puede acceder al recurso compartido Fiscal, confirmando la aplicación de las restricciones departamentales.

![E5-11](imagenes/entrega5/E5-11.jpg)

### CAPTURA E5-12 — Accesos de dirección a ambos departamentos

![E5-12](imagenes/entrega5/E5-12.jpg)

Se verifica que la cuenta «direccion1» puede acceder a los recursos compartidos Fiscal y Laboral gracias a su pertenencia a ambos grupos departamentales, permitiendo a dirección consultar la documentación de los dos departamentos.

### CAPTURA E5-13 — Accesos a General y restricciones de Confidencial

![E5-13.1](imagenes/entrega5/E5-13.1.jpg)

![E5-13.2](imagenes/entrega5/E5-13.2.jpg)

![E5-13.3](imagenes/entrega5/E5-13.3.jpg)

Se comprueba desde Windows 11 que los usuarios de los departamentos fiscal y laboral pueden acceder al recurso compartido General, mientras que el acceso a Confidencial queda reservado exclusivamente a Dirección. Los resultados obtenidos coinciden con la política de permisos establecida.

Durante las pruebas se detectó una errata en la ruta del recurso Confidencial dentro del archivo /etc/samba/smb.conf. Mediante el análisis de registros y la herramienta strace, se identificó y corrigió la ruta incorrecta (/svr/ en lugar de /srv/). Tras reiniciar Samba, se verificó el funcionamiento del recurso sin modificar sus permisos de seguridad.

## 3. Revisión del cortafuegos, SSH e IPv6

Se ha revisado el filtrado entre zonas, la restricción del acceso SSH al equipo administrativo autorizado y la política general de IPv6. Las pruebas realizadas a través de OPNsense permiten comprobar la aplicación de las reglas configuradas.

### CAPTURA E5-14 — Reglas iniciales y política IPv6

![E5-14](imagenes/entrega5/E5-14.jpg)

Se revisan las reglas existentes de la interfaz LAN de OPNsense. La política IPv4 permite el acceso a GLPI mediante HTTP, a Samba mediante SMB y restringe SSH al equipo administrativo (192.168.10.2). El resto del tráfico hacia la red de servidores queda bloqueado. Sin embargo, se identifica una regla general que permite el tráfico IPv6 sin restricciones equivalentes, por lo que se requiere su revisión.

### CAPTURA E5-15 — Reglas revisadas y política IPv6 definitiva

![E5-15](imagenes/entrega5/E5-15.jpg)

Se deshabilita la regla general que permitía el tráfico IPv6 desde la red LAN, dado que la infraestructura está diseñada sobre IPv4. Se mantienen las reglas de acceso autorizado a los servicios y las restricciones de comunicación con la red de servidores.

### CAPTURA E5-16 — SSH desde equipo administrativo autorizado

![E5-16](imagenes/entrega5/E5-16.jpg)

Se establece correctamente una conexión SSH desde el equipo administrativo autorizado (192.168.10.2) hacia Ubuntu Server (192.168.20.10). Mediante los comandos whoami, hostname y echo "$SSH_CONNECTION" se verifica la identidad del usuario, el servidor y las direcciones IP de la conexión.

### CAPTURA E5-17 — SSH desde un segundo equipo no autorizado

Desde un segundo equipo conectado a la red LAN, con dirección IP 192.168.10.3, se realiza una prueba de conexión TCP al puerto 22 de Ubuntu Server mediante nc. El código de salida 1 confirma que la conexión no se ha establecido.

![E5-17](imagenes/entrega5/E5-17.jpg)

### CAPTURA E5-18 — Registros de SSH permitido y bloqueado

![E5-18](imagenes/entrega5/E5-18.jpg)

Los registros de OPNsense confirman que el acceso SSH a Ubuntu Server está permitido desde el equipo administrativo (192.168.10.2) y bloqueado desde el segundo equipo de la LAN (192.168.10.3). Se verifica así el correcto funcionamiento de las reglas de restricción del acceso administrativo.

### CAPTURA E5-19 — Verificación de política IPv6 y bloqueo de MariaDB

![E5-19.1](imagenes/entrega5/E5-19.1.jpg)

![E5-19.2](imagenes/entrega5/E5-19.2.jpg)

![E5-19.3](imagenes/entrega5/E5-19.3.jpg)

![E5-19.4](imagenes/entrega5/E5-19.4.jpg)

Se verifica que el acceso directo a MariaDB (TCP 3306) desde la red LAN permanece bloqueado, tanto mediante PowerShell como mediante los registros de OPNsense.

Respecto a IPv6, se desactiva la regla general de autorización para evitar permisos innecesarios. Se comprueba que la interfaz LAN no tiene configurado direccionamiento IPv6 y que Ubuntu Server únicamente dispone de una dirección local de enlace, sin rutas IPv6 hacia otras redes. La infraestructura mantiene así su diseño basado en IPv4.

## 4. Configuración de HTTPS para GLPI

Se ha configurado TLS mediante un certificado autofirmado de laboratorio, verificando la confianza del cliente, el acceso seguro a GLPI mediante HTTPS y la redirección automática del tráfico HTTP.

### CAPTURA E5-20 — Certificado y configuración TLS de Apache sin claves privadas

![E5-20](imagenes/entrega5/E5-20.jpg)

Se genera un certificado TLS autofirmado de laboratorio mediante OpenSSL, con una clave RSA de 3072 bits y una validez de 365 días. Se configura Apache para ofrecer GLPI mediante HTTPS, permitiendo TLS 1.2 y TLS 1.3 y estableciendo la redirección permanente de HTTP a HTTPS. La clave privada queda protegida mediante permisos 600 y pertenece al usuario root.

### CAPTURA E5-21 — Validación de configuración y reglas HTTPS

![E5-21.1](imagenes/entrega5/E5-21.1.jpg)

![E5-21.2](imagenes/entrega5/E5-21.2.jpg)

![E5-21.3](imagenes/entrega5/E5-21.3.jpg)

Se incorpora una regla en OPNsense que permite el tráfico HTTPS (TCP 443) desde la red LAN hacia Ubuntu Server, manteniendo las restricciones de acceso existentes. Se verifica la conectividad desde Windows mediante PowerShell, obteniendo un resultado satisfactorio. Asimismo, se valida la configuración de Apache, su estado operativo y la respuesta HTTP 200 mediante una conexión HTTPS con validación del certificado.

### CAPTURA E5-22 — Acceso HTTPS a GLPI y certificado válido para el cliente

![E5-22](imagenes/entrega5/E5-22.jpg)

Se verifica el acceso HTTPS a GLPI desde Windows mediante un certificado autofirmado de confianza, sin advertencias de seguridad y con validez hasta el 5 de diciembre de 2027.

### CAPTURA E5-23 — Comprobación de la política HTTP

Se verifica la redirección automática de HTTP a HTTPS mediante el código de respuesta 301, evitando el acceso directo a GLPI mediante HTTP.

![E5-23](imagenes/entrega5/E5-23.jpg)

## 5. VPN y acceso remoto seguro

Se ha implementado WireGuard en OPNsense mediante un cliente Alpine Linux situado en una red externa simulada. El acceso remoto queda limitado a los recursos autorizados, sin exposición directa a Internet.

### CAPTURA E5-24 — Configuración del túnel y cliente sin claves privadas

![E5-24.1](imagenes/entrega5/E5-24.1.jpg)

![E5-24.2](imagenes/entrega5/E5-24.2.jpg)

![E5-24.3](imagenes/entrega5/E5-24.3.jpg)

Se configura WireGuard en OPNsense mediante la red VPN 10.10.30.0/24 y el puerto UDP 51820. El cliente Alpine Linux, inicialmente utilizado en modo Live, se instala de forma permanente para conservar su configuración y se administra mediante SSH desde Windows PowerShell. Se configura el túnel con la dirección 10.10.30.2/32 y se protegen los archivos de configuración mediante permisos restrictivos, sin exponer las claves privadas.

### CAPTURA E5-25 — Reglas de acceso VPN

![E5-25.1](imagenes/entrega5/E5-25.1.jpg)

![E5-25.2](imagenes/entrega5/E5-25.2.jpg)

![E5-25.3](imagenes/entrega5/E5-25.3.jpg)

Se configura OPNsense para permitir conexiones WireGuard mediante UDP 51820 desde la red externa simulada. Se adapta la configuración WAN al direccionamiento privado del laboratorio y se restringe el acceso VPN a GLPI mediante HTTPS (TCP 443), bloqueando y registrando el resto del tráfico IPv4 del cliente VPN.

### CAPTURA E5-26 — Conexión desde red externa simulada y establecimiento del túnel

![E5-26.1](imagenes/entrega5/E5-26.1.jpg)

![E5-26.2](imagenes/entrega5/E5-26.2.jpg)

OPNsense confirma el establecimiento del túnel, identifica al cliente externo 192.168.100.144:41127 y registra el intercambio de datos.

![E5-26.3](imagenes/entrega5/E5-26.3.jpg)

![E5-26.4](imagenes/entrega5/E5-26.4.jpg)

![E5-26.5](imagenes/entrega5/E5-26.5.jpg)

Se verifica el establecimiento del túnel WireGuard desde el cliente Alpine Linux situado en la red externa simulada. Se configura su arranque automático mediante OpenRC y, tras detectar una incidencia inicial, se actualiza la caché de dependencias del sistema. Un segundo reinicio confirma la persistencia de la configuración y el establecimiento automático del túnel VPN sin intervención manual.

### CAPTURA E5-27 — Acceso remoto a recursos autorizados

![E5-27.1](imagenes/entrega5/E5-27.1.jpg)

![E5-27.2](imagenes/entrega5/E5-27.2.jpg)

![E5-27.3](imagenes/entrega5/E5-27.3.jpg)

Se verifica el acceso remoto a GLPI desde el cliente Alpine a través del túnel WireGuard, obteniendo una respuesta HTTP 200 mediante HTTPS y validando el certificado del servidor. Los registros de OPNsense confirman la aplicación de la regla de acceso autorizada al puerto TCP 443.

### CAPTURA E5-28 — Denegación de recursos no autorizados y registros

![E5-28.1](imagenes/entrega5/E5-28.1.jpg)

![E5-28.2](imagenes/entrega5/E5-28.2.jpg)

Se comprueba la aplicación de la política de acceso restringido desde el cliente VPN mediante pruebas de conectividad TCP. OPNsense bloquea los accesos a HTTP (80), SSH (22), Samba (445) y MariaDB (3306), permitiendo únicamente el acceso HTTPS (443) a GLPI. Los registros del cortafuegos confirman la aplicación de las reglas configuradas sobre la interfaz WireGuard.

## 6. Bastionado de sistemas y servicios

Se han revisado las cuentas, permisos, actualizaciones, puertos y configuraciones de Linux, Apache, MariaDB, Samba, GLPI y OPNsense, aplicando medidas de seguridad y verificando el funcionamiento de los servicios.

### CAPTURA E5-29 — Estado de actualizaciones y servicios

![E5-29.1](imagenes/entrega5/E5-29.1.jpg)

![E5-29.2](imagenes/entrega5/E5-29.2.jpg)

Se actualizan los paquetes de Ubuntu Server, incluido el kernel a la versión 7.0.0-48-generic. Tras reiniciar el servidor, se verifica que no existen actualizaciones pendientes y que los servicios Apache, MariaDB, Samba, SSH y Rsyslog permanecen activos, sin detectarse unidades en estado de error.

### CAPTURA E5-30 — Configuración de seguridad SSH y cuentas Linux

![E5-30.1](imagenes/entrega5/E5-30.1.jpg)

![E5-30.2](imagenes/entrega5/E5-30.2.jpg)

Se refuerza la seguridad del servicio SSH deshabilitando el acceso directo como root, las contraseñas vacías y el reenvío X11. Se limita la autenticación a tres intentos y 60 segundos, autorizando únicamente al usuario pimasadmin. Se mantiene la autenticación mediante contraseña y clave pública. Asimismo, se verifica que las cuentas de Samba carecen de acceso interactivo al sistema y que el servicio SSH continúa operativo tras aplicar los cambios.

### CAPTURA E5-31 — Puertos en escucha y restricción de MariaDB

![E5-31.1](imagenes/entrega5/E5-31.1.jpg)

![E5-31.2](imagenes/entrega5/E5-31.2.jpg)

Se revisan los puertos en escucha de Ubuntu Server y se verifica que MariaDB está configurada exclusivamente para conexiones locales mediante la dirección 127.0.0.1. Desde el equipo Windows se comprueba que el acceso remoto al puerto 3306 no está permitido, mientras que el servicio HTTPS permanece accesible a través del puerto 443. No ha sido necesario modificar la configuración de MariaDB.

### CAPTURA E5-32 — Configuración de seguridad web y Samba

![E5-32.1](imagenes/entrega5/E5-32.1.jpg)

![E5-32.2](imagenes/entrega5/E5-32.2.jpg)

![E5-32.3](imagenes/entrega5/E5-32.3.jpg)

Se refuerza la seguridad de Apache ocultando la información de versión, deshabilitando el método TRACE e incorporando cabeceras de protección contra clickjacking y la interpretación incorrecta de tipos MIME. En Samba se deshabilita el acceso de invitados, se restringe la autenticación a NTLMv2 y se establece la firma obligatoria de las comunicaciones mediante SMB2 y SMB3. Se verifica el funcionamiento de HTTPS y el acceso autorizado a la carpeta Fiscal mediante SMB 3.1.1 con firma habilitada.

### CAPTURA E5-33 — Perfiles GLPI fiscal, laboral, dirección y técnico

![E5-33.1](imagenes/entrega5/E5-33.1.jpg)

![E5-33.2](imagenes/entrega5/E5-33.2.jpg)

![E5-33.3](imagenes/entrega5/E5-33.3.jpg)

Se crean cuatro perfiles personalizados en GLPI, adaptados a los departamentos Fiscal, Laboral, Dirección y Soporte Técnico. Se configuran sus permisos siguiendo el principio de mínimo privilegio y se crean cuatro usuarios ficticios con credenciales independientes. Finalmente, mediante una consulta a MariaDB, se verifica la correcta asignación de los perfiles a cada usuario.

### CAPTURA E5-34 — Autenticación válida e inválida y permisos por perfil

![E5-34.1](imagenes/entrega5/E5-34.1.jpg)

Se verifica la autenticación del usuario fiscal1 y su acceso a la interfaz simplificada de GLPI, destinada a la comunicación y seguimiento de incidencias.

![E5-34.2](imagenes/entrega5/E5-34.2.jpg)

![E5-34.3](imagenes/entrega5/E5-34.3.jpg)

Se intenta acceder directamente a la administración de usuarios mediante su URL. GLPI deniega el acceso por falta de permisos y se comprueba que GLPI rechaza el inicio de sesión cuando se introducen credenciales incorrectas.

![E5-34.4](imagenes/entrega5/E5-34.4.jpg)

Se valida el acceso del usuario laboral1 a la interfaz simplificada, conforme a los permisos asignados a su perfil.

![E5-34.5](imagenes/entrega5/E5-34.5.jpg)

Se verifica el acceso a la interfaz estándar de GLPI, que proporciona mayores opciones de consulta y supervisión.

![E5-34.6](imagenes/entrega5/E5-34.6.jpg)

Se comprueba que el usuario de Dirección no puede acceder a la gestión de perfiles y autorizaciones, reservada al administrador.

![E5-34.7](imagenes/entrega5/E5-34.7.jpg)

![E5-34.8](imagenes/entrega5/E5-34.8.jpg)

Se verifica el inicio de sesión del usuario tecnico1 y su acceso a la interfaz estándar de GLPI, donde se encuentran las herramientas de soporte y gestión de activos y se comprueba que el usuario tecnico1, pese a disponer de permisos para la gestión técnica de incidencias y activos, tiene restringido el acceso a la administración de perfiles de seguridad de GLPI.

### CAPTURA E5-35 — Creación de ticket y activo ficticios

![E5-35.1](imagenes/entrega5/E5-35.1.jpg)

Se registra una incidencia ficticia desde el perfil Fiscal, relacionada con el acceso a una carpeta compartida mediante Samba. GLPI genera correctamente el ticket con identificador 1, verificando que el empleado puede comunicar incidencias al servicio técnico.

![E5-35.2](imagenes/entrega5/E5-35.2.jpg)

Se verifica que el usuario tecnico1 puede gestionar las incidencias registradas por otros empleados, asignándose el ticket nº 1 y modificando su estado de «Nuevo» a «En curso (asignado)».

![E5-35.3](imagenes/entrega5/E5-35.3.jpg)

Se registra el equipo ficticio PC-FISCAL-01 en el inventario de GLPI, asignándole un número de serie, un identificador de inventario, un usuario y un técnico responsable. Se verifica así que el perfil Técnico dispone de permisos para crear activos informáticos.

![E5-35.4](imagenes/entrega5/E5-35.4.jpg)

Se vincula el activo PC-FISCAL-01 a la incidencia registrada por el departamento Fiscal, asignada al técnico responsable. Se verifica que GLPI permite relacionar las incidencias con los equipos del inventario y realizar su seguimiento.

### CAPTURA E5-36 — Persistencia de datos tras reinicio

![E5-36.1](imagenes/entrega5/E5-36.1.jpg)

Se observa que el servidor lleva un minuto en funcionamiento y que los cinco servicios están activos.

![E5-36.2](imagenes/entrega5/E5-36.2.jpg)

Mediante una consulta SQL a MariaDB, se verifica que los cuatro usuarios departamentales y sus perfiles de autorización permanecen almacenados tras el reinicio del servidor.

![E5-36.3](imagenes/entrega5/E5-36.3.jpg)

Se comprueba mediante consultas SQL que la incidencia registrada y el equipo ficticio permanecen almacenados en MariaDB tras el reinicio, conservando sus identificadores y datos originales.

![E5-36.4](imagenes/entrega5/E5-36.4.jpg)

Se verifica la persistencia de la relación entre la incidencia y el activo asociado mediante una consulta SQL sobre las tablas de GLPI. El reinicio del servidor no ha provocado pérdidas de los datos comprobados.

## 7. Revisión y análisis de registros

Se han revisado los registros de acceso, errores y eventos de los servicios y del cortafuegos, identificando su origen, acción y significado, así como su correspondencia con las pruebas realizadas.

### CAPTURA E5-37 — Registros Apache y GLPI

![E5-37.1](imagenes/entrega5/E5-37.1.jpg)

Se analizan los registros de acceso de Apache, identificando peticiones HTTPS procedentes del equipo autorizado 192.168.10.2 hacia el servidor 192.168.20.10:443. Se observan operaciones GET y POST relacionadas con la gestión de incidencias en GLPI, con códigos HTTP 200 (petición correcta) y 302 (redirección).

![E5-37.2](imagenes/entrega5/E5-37.2.jpg)

Se revisa el registro de errores de Apache, identificando advertencias de PHP relacionadas con la optimización PCRE JIT y eventos informativos correspondientes a la parada y posterior arranque del servicio. Las advertencias detectadas no han impedido el funcionamiento de GLPI durante las pruebas realizadas.

![E5-37.3](imagenes/entrega5/E5-37.3.jpg)

Se revisa el registro de eventos de GLPI, identificando autenticaciones correctas e incorrectas, usuarios implicados, fecha, hora y dirección IP de origen. Los eventos registrados coinciden con las pruebas de autenticación realizadas anteriormente, permitiendo verificar su trazabilidad.

### CAPTURA E5-38 — Registros SSH y Samba

![E5-38.1](imagenes/entrega5/E5-38.1.jpg)

Se revisan los registros del servicio SSH mediante journalctl, verificando las conexiones administrativas desde el equipo autorizado, la identificación del usuario y los eventos de recarga y reinicio del servicio. Se confirma la trazabilidad de los accesos administrativos.

![E5-38.2](imagenes/entrega5/E5-38.2.jpg)

El análisis de los registros de Samba permite identificar una incidencia del 5 de diciembre relacionada con una ruta incorrecta del recurso compartido Confidencial (/svr/samba/confidencial).

![E5-38.3](imagenes/entrega5/E5-38.3.jpg)

Se comprueba que la configuración actual de Samba contiene la ruta corregida (/srv/samba/confidencial), así como las rutas correspondientes a los recursos General, Fiscal y Laboral.

![E5-38.4](imagenes/entrega5/E5-38.4.jpg)

Se revisan los registros del servicio Samba, verificando su arranque tras el reinicio del servidor y la ausencia de errores en los últimos eventos registrados.

### CAPTURA E5-39 — Registros MariaDB y OPNsense

![E5-39.1](imagenes/entrega5/E5-39.1.jpg)

Se analizan los registros de MariaDB tras el reinicio del servidor, verificando la correcta inicialización del motor de base de datos y su disponibilidad. Se confirma que el servicio mantiene la escucha restringida a la interfaz local (127.0.0.1:3306).

![E5-39.2](imagenes/entrega5/E5-39.2.jpg)

Se analizan los registros de OPNsense, verificando las conexiones permitidas desde la red LAN hacia el servidor Ubuntu mediante las reglas específicas de administración SSH y acceso HTTPS a GLPI.

![E5-39.3](imagenes/entrega5/E5-39.3.jpg)

Se verifica el registro de conexiones bloqueadas por OPNsense, identificando tráfico NetBIOS, ICMP e intentos de conexión directa a MariaDB. Los eventos confirman la aplicación de la política de restricción de accesos entre la red LAN y la red de servidores.

## 8. Estrategia de copias de seguridad

Se ha implementado una estrategia de copias de seguridad mediante un dispositivo USB externo de 64 GB, con ejecución automatizada diaria, retención de siete días y comprobaciones de integridad. También se han realizado copias de las configuraciones de la infraestructura.

### CAPTURA E5-40 — Identificación y capacidad del almacenamiento externo

![E5-40](imagenes/entrega5/E5-40.jpg)

Se identifica el dispositivo USB Kingston DataTraveler 3.0, con una capacidad reconocida de 57,7 GiB y sistema de archivos exFAT. Se verifica su montaje en /mnt/backup y la creación de los directorios destinados a las copias de seguridad de Samba, MariaDB, GLPI, OPNsense y sus registros.

### CAPTURA E5-41 — Copia de Samba y permisos

![E5-41](imagenes/entrega5/E5-41.jpg)

Se realiza una copia de seguridad de los directorios compartidos de Samba mediante TAR, almacenándola en el dispositivo USB externo. Se utilizan las opciones --acls y --xattrs para conservar las listas de control de acceso y los atributos extendidos. Posteriormente, se verifica la creación del archivo comprimido y se inspecciona su contenido, comprobando la inclusión de los recursos compartidos y los archivos de prueba, junto con sus propietarios, grupos y permisos.

### CAPTURA E5-42 — Copia lógica de MariaDB y archivos de GLPI

![E5-42](imagenes/entrega5/E5-42.jpg)

Se realizan copias de seguridad de la base de datos MariaDB y de los archivos de GLPI, incluyendo los directorios de datos y configuración. Los respaldos se almacenan comprimidos en el dispositivo USB externo. Se comprueba la integridad de ambos archivos mediante gzip -t, obteniendo resultados correctos.

### CAPTURA E5-43 — Copia de configuraciones relevantes, incluido OPNsense

![E5-43](imagenes/entrega5/E5-43.jpg)

Se realizan copias de seguridad de las configuraciones de Ubuntu Server y OPNsense, almacenándolas en el dispositivo USB externo. Se verifica la integridad del archivo TAR de Ubuntu y la validez del XML exportado de OPNsense.

### CAPTURA E5-44 — Automatización, retención y verificación de copias

![E5-44.1](imagenes/entrega5/E5-44.1.jpg)

![E5-44.2](imagenes/entrega5/E5-44.2.jpg)

Se configura un sistema automatizado de copias de seguridad mediante un script Bash y un temporizador de Systemd, programado para ejecutarse diariamente a las 02:00. El proceso realiza copias de Samba, MariaDB, GLPI y configuraciones de Ubuntu, comprueba la integridad de los archivos generados y aplica una política de retención de siete días. Las ejecuciones quedan registradas en un fichero de logs para facilitar su seguimiento y verificación.

## 9. Pruebas de restauración

Se han realizado pruebas de recuperación de documentos, bases de datos y archivos de GLPI en ubicaciones independientes, verificando su integridad sin sobrescribir los datos operativos.

### CAPTURA E5-45 — Restauración de documentos y verificación de contenido y permisos

![E5-45](imagenes/entrega5/E5-45.jpg)

La prueba verifica la restauración de una copia de seguridad de Samba en un directorio temporal, sin alterar los datos originales. Se comprueba la integridad de los archivos mediante SHA-256 y se comparan los permisos, propietarios y grupos con los del sistema de origen. Ambas comprobaciones coinciden, por lo que la restauración se considera satisfactoria.

### CAPTURA E5-46 — Restauración de MariaDB en entorno de prueba

![E5-46](imagenes/entrega5/E5-46.jpg)

La copia de seguridad de MariaDB se ha restaurado en una base de datos independiente denominada glpi_restauracion, sin modificar la base de datos operativa glpi.

Se ha comprobado la integridad del archivo comprimido, la correspondencia del número de tablas entre ambas bases de datos y la integridad de las tablas recuperadas mediante mariadb-check.

### CAPTURA E5-47 — Verificación de datos recuperados y archivos de GLPI

Se ha comprobado la recuperación de los archivos de GLPI mediante SHA256 y la conservación de sus permisos. También se han comparado las bases de datos original y restaurada, obteniendo el mismo número de tablas y registros.

![E5-47](imagenes/entrega5/E5-47.jpg)

## 10. Implementación IDS/IPS

Se ha implementado Suricata en OPNsense, verificando sus capacidades de detección y bloqueo mediante tráfico de prueba controlado. También se ha comprobado el consumo de recursos y el estado de los servicios tras su activación.

### CAPTURA E5-48 — Configuración IDS/IPS y reglas activas

![E5-48.1](imagenes/entrega5/E5-48.1.jpg)

![E5-48.2](imagenes/entrega5/E5-48.2.jpg)

Se ha configurado Suricata en modo IDS sobre la interfaz LAN, incorporando el conjunto Emerging Scan, compuesto por 367 reglas. Se han revisado y habilitado reglas relacionadas con la detección de escaneos de red.

### CAPTURA E5-49 — Alerta de detección de tráfico de prueba

![E5-49.1](imagenes/entrega5/E5-49.1.jpg)

![E5-49.2](imagenes/entrega5/E5-49.2.jpg)

Se verifica el funcionamiento del IDS mediante una regla personalizada que genera una alerta ante una conexión desde 192.168.10.2 hacia 192.168.20.10 por el puerto 80. El tráfico se detecta sin bloquearse, conforme al modo IDS configurado.

### CAPTURA E5-50 — Bloqueo IPS y registro correspondiente

![E5-50.1](imagenes/entrega5/E5-50.1.jpg)

Se configura Suricata en modo Netmap (IPS) sobre la interfaz LAN, habilitando la capacidad de bloqueo de tráfico.

Una vez finalizada la prueba, se deshabilita la regla personalizada de bloqueo para restablecer las comunicaciones autorizadas, manteniendo Suricata operativo en modo IPS.

![E5-50.2](imagenes/entrega5/E5-50.2.jpg)

Se configura una regla personalizada con acción Drop para bloquear el tráfico entre el equipo Windows y Ubuntu Server.

![E5-50.3](imagenes/entrega5/E5-50.3.jpg)

Se comprueba que la conexión TCP desde Windows hacia Ubuntu Server por el puerto 80 resulta fallida tras activar la regla de bloqueo.

![E5-50.4](imagenes/entrega5/E5-50.4.jpg)

Suricata registra el bloqueo del tráfico HTTP entre Windows y Ubuntu Server, confirmando el funcionamiento del modo IPS mediante la acción «blocked».

### CAPTURA E5-51 — Consumo de recursos y funcionamiento de servicios

![E5-51.1](imagenes/entrega5/E5-51.1.jpg)

Se comprueba el consumo de recursos de OPNsense tras activar el IPS, con una ocupación de memoria del 45,94 % y los servicios activos, sin observar saturación de recursos en el momento de la prueba.

![E5-51.2](imagenes/entrega5/E5-51.2.jpg)

Se verifica que Apache, MariaDB, Samba, SSH y Rsyslog permanecen activos tras las pruebas de detección y bloqueo realizadas con Suricata.

## 11. Plan de pruebas y cumplimiento de requisitos

Se mantienen los identificadores originales P-01 a P-11 y se incorporan las pruebas P-12 a P-17 para verificar los requisitos adicionales de seguridad. La siguiente tabla recoge los procedimientos realizados, los resultados esperados, los resultados obtenidos y las referencias a las evidencias documentadas durante la implementación y validación de la infraestructura.

| Prueba | Requisito | Procedimiento | Resultado esperado | Obtenido | Evidencia |
| --- | --- | --- | --- | --- | --- |
| P-01 | RS-02 | Acceder por HTTPS | Acceso correcto | Acceso correcto a GLPI mediante HTTPS, certificado de confianza y respuesta HTTP 200. | E5-20 a E5-23 |
| P-02 | RS-02, RS-03 | SSH no autorizado | Bloqueo registrado | Conexión desde 192.168.10.3 bloqueada y registrada en OPNsense. | E5-17, E5-18 |
| P-03 | RS-01 | Conectar a TCP/3306 | Denegado | Acceso remoto denegado. MariaDB escucha únicamente en 127.0.0.1. | E5-19, E5-31 |
| P-04 | RF-01, RF-02 | Probar cuentas y perfiles | Permisos por rol | Autenticación y restricciones de acceso verificadas para los cuatro perfiles de GLPI. | E5-33, E5-34 |
| P-05 | RF-03, RF-04 | Crear ticket y activo; reiniciar | Datos conservados | Ticket, activo y relación entre ambos conservados tras el reinicio. | E5-35, E5-36 |
| P-06 | RS-04 | Restaurar datos ficticios | Datos recuperados | Documentos y datos recuperados en un entorno independiente, conservando su integridad. | E5-45 a E5-47 |
| P-07 | RS-05 | Revisar puertos y servicios | Solo necesarios | Servicios necesarios operativos y puertos revisados. Acceso remoto a MariaDB restringido. | E5-29 a E5-32 |
| P-08 | Permisos Samba | Acceso fiscal y laboral cruzado | Fiscal permitido; laboral denegado | El usuario fiscal1 accede a Fiscal y tiene denegado el acceso a Laboral. | E5-08, E5-09 |
| P-09 | Permisos Samba | Acceso laboral y fiscal cruzado | Laboral permitido; fiscal denegado | El usuario laboral1 accede a Laboral y tiene denegado el acceso a Fiscal. | E5-10, E5-11 |
| P-10 | RS-02, RS-03 | SSH autorizado y no autorizado | Permiso y bloqueo | Acceso permitido desde 192.168.10.2 y bloqueado desde 192.168.10.3. Ambos eventos registrados. | E5-16 a E5-18 |
| P-11 | RS-04 | Restaurar documentos y aplicación | Recuperación verificable | Documentos, base de datos y archivos de GLPI recuperados y comprobados mediante pruebas de integridad. | E5-45 a E5-47 |
| P-12 | IPv6 | Revisar reglas y tráfico | Sin vías no autorizadas | Regla general IPv6 deshabilitada. Ausencia de direccionamiento y rutas IPv6 hacia otras redes en los elementos comprobados. | E5-14, E5-15, E5-19 |
| P-13 | VPN | Conectar desde red externa | Túnel operativo | Túnel WireGuard establecido desde la red externa simulada y arranque automático verificado. | E5-24 a E5-26 |
| P-14 | VPN | Probar recursos permitidos y restringidos | Filtrado correcto | HTTPS permitido. HTTP, SSH, SMB y MariaDB bloqueados y registrados. | E5-27, E5-28 |
| P-15 | RS-04 | Verificar ejecución y retención de copias | Copias íntegras | Copias generadas y verificadas. Automatización diaria y retención de siete días configuradas. | E5-40 a E5-44 |
| P-16 | IDS/IPS | Generar tráfico de prueba | Detección y bloqueo | Detección en modo IDS y bloqueo efectivo en modo IPS, con registro de ambos eventos. | E5-48 a E5-51 |
| P-17 | RS-03, RS-05 | Revisar logs y bastionado | Eventos interpretados y medidas verificadas | Registros analizados y medidas de bastionado aplicadas y comprobadas. | E5-29 a E5-32, E5-37 a E5-39 |

## 12. Incidencias, soluciones y limitaciones

### 12.1. Incidencias detectadas y soluciones aplicadas

Durante la implementación y validación de la infraestructura se han identificado diferentes incidencias técnicas. Para su resolución se han utilizado herramientas de diagnóstico, revisión de configuraciones, análisis de registros y pruebas de conectividad.

| Incidencia | Causa | Solución aplicada | Verificación posterior |
| --- | --- | --- | --- |
| Imposibilidad de acceder al recurso Confidencial de Samba. | Ruta incorrecta en smb.conf (/svr/ en lugar de /srv/). | Análisis de registros mediante herramientas de diagnóstico y strace, corrección de la ruta y reinicio del servicio. | Acceso correcto de Dirección y denegación a usuarios no autorizados. E5-13 y E5-38. |
| Separación insuficiente de la documentación departamental. | La estructura inicial únicamente contemplaba General y Confidencial. | Creación de recursos Fiscal y Laboral, grupos específicos y permisos diferenciados. | Pruebas de acceso autorizado y denegado. E5-03 a E5-13. |
| Política IPv6 demasiado permisiva. | Existencia de una regla general de autorización IPv6 en OPNsense. | Deshabilitación de la regla y revisión del direccionamiento y las rutas. | Comprobación de la configuración IPv6. E5-14, E5-15 y E5-19. |
| Pérdida de la configuración del cliente VPN tras reiniciar. | Utilización inicial de Alpine Linux en modo Live, sin instalación permanente. | Instalación del sistema operativo en el disco virtual y nueva configuración del cliente WireGuard. | Persistencia de archivos y configuración tras reiniciar. E5-24 y E5-26. |
| WireGuard no se iniciaba automáticamente tras reiniciar Alpine Linux. | Problema inicial con el registro del servicio y las dependencias de OpenRC. | Configuración del servicio de arranque y actualización de la caché de dependencias mediante rc-update -u. | Establecimiento automático del túnel tras reiniciar. E5-26. |
| Dificultad para generar alertas mediante las reglas de detección de Suricata. | El tráfico de escaneo generado no produjo las alertas esperadas. | Revisión de reglas y configuración de una regla personalizada para realizar una prueba controlada. | Detección en modo IDS y bloqueo en modo IPS. E5-49 y E5-50. |
| Advertencias de PHP en los registros de Apache. | Advertencias relacionadas con la optimización PCRE JIT. | Revisión de los registros y comprobación del funcionamiento de GLPI. | La aplicación permanece operativa durante las pruebas. E5-37. |

### 12.2. Limitaciones del entorno

La infraestructura se ha implementado en un entorno virtualizado que reproduce las necesidades de una pequeña asesoría. Aunque permite comprobar los requisitos planteados, presenta las siguientes limitaciones:

Recursos físicos: las máquinas virtuales comparten los recursos del equipo anfitrión, que dispone de 12 GB de memoria RAM. Esta limitación condiciona el número de equipos que pueden ejecutarse simultáneamente y la realización de pruebas de carga intensivas.

Entorno de red simulado: las redes de usuarios, servidores y acceso externo se reproducen mediante redes virtuales de VMware. La VPN se ha validado desde una red externa simulada, sin exposición directa a Internet.

Certificado TLS: se utiliza un certificado autofirmado de laboratorio, incorporado al almacén de confianza del cliente. En un entorno de producción sería recomendable utilizar un certificado emitido por una autoridad de certificación reconocida o una infraestructura de certificación interna.

Almacenamiento de copias: las copias de seguridad se almacenan en un dispositivo USB externo de 64 GB. No se dispone de un segundo almacenamiento independiente ni de copias externas a las instalaciones.

Retención de copias: se ha configurado una ejecución diaria a las 02:00 y una retención de siete días. Se ha comprobado la ejecución del proceso y la integridad de las copias generadas, aunque no se ha completado un ciclo real de siete días.

Restauración: se ha comprobado la recuperación de documentos, bases de datos y archivos de GLPI en ubicaciones independientes, sin realizar una recuperación completa de toda la infraestructura ante un desastre.

IDS/IPS: las pruebas de Suricata se han realizado mediante tráfico controlado y reglas personalizadas. No se ha evaluado su eficacia frente a un conjunto amplio de amenazas ni bajo condiciones de carga propias de producción.

Datos y usuarios: todos los documentos, cuentas, incidencias y activos utilizados son ficticios. No se ha tratado información personal o empresarial real.

### 12.3. Desviaciones y ajustes respecto al diseño inicial

Durante el desarrollo del proyecto se han introducido ajustes respecto a la propuesta inicial, motivados por las necesidades detectadas durante la implementación, las observaciones de la profesora y las limitaciones del laboratorio.

| Elemento | Diseño inicial | Implementación definitiva | Justificación |
| --- | --- | --- | --- |
| Direccionamiento de usuarios | 10.10.10.0/24 | 192.168.10.0/24 | Adaptación al entorno virtual implementado. |
| Direccionamiento de servidores | 10.10.20.0/24 | 192.168.20.0/24 | Adaptación al entorno virtual implementado. |
| Recursos de OPNsense | 3 GB de RAM | 2 GB de RAM | Optimización del consumo de memoria del equipo anfitrión. |
| Organización documental | Separación departamental prevista; General y Confidencial implementados en la Entrega 4. | General, Confidencial, Fiscal y Laboral. | Adecuación a las necesidades de la asesoría y separación de permisos. |
| Acceso remoto | VPN prevista en el diseño. | WireGuard con cliente Alpine Linux instalado de forma permanente. | Validación del acceso remoto seguro y restringido. |
| Administración de máquinas virtuales | Consola de VMware. | Administración mediante SSH desde Windows PowerShell. | Facilitar la ejecución de comandos, reducir errores de introducción y mejorar la recogida de evidencias. |
| Detección de intrusiones | IDS/IPS previsto en el diseño. | Suricata sobre OPNsense en modo Netmap (IPS). | Incorporación de capacidades de detección y bloqueo de tráfico. |

Los ajustes realizados mantienen los objetivos originales de segmentación, seguridad, control de accesos y disponibilidad de los servicios, adaptando su implementación a los recursos disponibles.

## 13. Repositorio y valoración de la entrega

Repositorio: https://github.com/JCondeB/PIMAS-ASIR

Documentación: https://jcondeb.github.io/PIMAS-ASIR/

### CAPTURA E5-52 — Entrega 5 publicada en GitHub Pages

![E5-52 — Entrega 5 publicada en GitHub Pages](imagenes/entrega5/E5-52.jpg)

Se comprueba la publicación de la Entrega 5 en GitHub Pages, integrada en la documentación general del proyecto PIMAS y accesible desde el menú de navegación.
