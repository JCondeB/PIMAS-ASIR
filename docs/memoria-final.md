# Diseño e implementación de una infraestructura informática segura para una asesoría

Asesoría Tajo Gestión, S. L. · Empresa ficticia en Talavera de la Reina

Jesús Conde  
IES Ribera del Tajo · Administración de Sistemas Informáticos en Red  
Curso 2026–2027 · 14 de diciembre de 2026

Repositorio: <https://github.com/JCondeB/PIMAS-ASIR>  
Documentación: <https://jcondeb.github.io/PIMAS-ASIR/>

**Documentos definitivos:** [Descargar PDF](memoria-final/Memoria_PIMAS_Final.pdf) · [Descargar Word](memoria-final/Memoria_PIMAS_Final.docx)

## Resumen

Se ha diseñado, implantado y validado un laboratorio que representa las necesidades de una asesoría de 18 empleados.

La solución integra segmentación mediante OPNsense, Ubuntu Server, GLPI y MariaDB, compartición documental con Samba, HTTPS, VPN WireGuard, Suricata y copias de seguridad.

Las 17 pruebas finales documentadas permiten evaluar el alcance funcional y de seguridad del prototipo, sin equipararlo a una infraestructura de producción.

Esta memoria sintetiza las decisiones y resultados; las cinco entregas conservan el detalle técnico y las evidencias originales.

Palabras clave: **segmentación de redes, OPNsense, GLPI, seguridad perimetral, recuperación de datos**.

## 1. Contexto empresarial y necesidades

Asesoría Tajo Gestión, S. L. es una empresa ficticia de una oficina y 18 trabajadores, distribuidos entre dirección/administración, fiscal-contable y laboral. Atiende a autónomos y pequeñas empresas y gestiona declaraciones tributarias, contratos, nóminas y datos identificativos. El escenario inicial supone un crecimiento sin revisión integral de la red, permisos poco diferenciados, acceso remoto sin procedimiento definido y recuperación insuficientemente comprobada. No se trata de una auditoría de una empresa real.

| **Necesidad**                     | **Respuesta implantada**                     |
|-----------------------------------|----------------------------------------------|
| Confidencialidad fiscal y laboral | Carpetas y grupos Samba diferenciados        |
| Soporte interno e inventario      | GLPI con perfiles y MariaDB                  |
| Control de comunicaciones         | Redes separadas y reglas OPNsense            |
| Acceso remoto                     | WireGuard con acceso limitado a HTTPS        |
| Recuperación y trazabilidad       | Copias, restauración y revisión de registros |

La solución distingue la gestión documental de la gestión de incidencias. Los expedientes no se almacenan en GLPI: Samba proporciona el acceso a documentos y GLPI registra solicitudes internas y activos. Se emplean datos ficticios y cuentas representativas, no 18 puestos físicos. Véanse Entregas 1 y 2.

## 2. Objetivos, alcance y requisitos

Objetivo general: diseñar, implementar y validar una infraestructura segura proporcionada a las necesidades de una asesoría pequeña. Los objetivos específicos se concretan en los siguientes resultados verificables:

OE-01. Separar usuarios y servidores y controlar los flujos entre redes.

OE-02. Implantar gestión de incidencias e inventario con autenticación, perfiles y persistencia de datos.

OE-03. Proteger los documentos mediante permisos departamentales diferenciados.

OE-04. Restringir la administración y el acceso remoto, reforzar los servicios y revisar sus registros.

OE-05. Automatizar las copias y comprobar la recuperación de datos.

OE-06. Validar la detección y el bloqueo de tráfico de prueba y documentar el proceso.

El alcance excluye el despliegue productivo, datos reales, desarrollo de software propio, alta disponibilidad, Active Directory completo, SIEM empresarial y certificación legal. La VPN inicialmente condicionada y el IDS/IPS inicialmente opcional se incorporaron al alcance final por evolución del proyecto y las indicaciones docentes.

## 3. Arquitectura definitiva

![E2-esquema-provisional](imagenes/memoria-final/E2-esquema-provisional.png)

**Entrega 2 — Esquema lógico provisional. El diseño inicial contemplaba las redes 10.10.10.0/24 y 10.10.20.0/24; el esquema siguiente representa la implantación final.**

![arquitectura-definitiva](imagenes/memoria-final/arquitectura-definitiva.png)

Figura 1. Arquitectura lógica definitiva del laboratorio. Las direcciones WAN corresponden a las observadas durante las pruebas y pueden variar por DHCP. El cliente temporal .3 representa un origen no autorizado; no es un puesto permanente.

Windows 11 utiliza VMnet2 y una ruta a 192.168.20.0/24 vía 192.168.10.1. Ubuntu está conectado únicamente a VMnet3. Así, las comunicaciones entre usuarios y servidor atraviesan OPNsense. VMnet8 simula la red externa mediante NAT; no se ha publicado GLPI directamente en Internet.

## 4. Tecnologías y justificación

| **Tecnología**                     | **Justificación y alternativa**                                                                                  |
|------------------------------------|------------------------------------------------------------------------------------------------------------------|
| VMware Workstation 16 Pro (16.2.4) | Hipervisor disponible; redes virtuales diferenciadas sin adquirir equipos físicos. VirtualBox sería otra opción. |
| OPNsense 26.7                      | Filtrado por origen, destino y puerto, NAT, VPN, registros e IDS/IPS integrados. Alternativa: pfSense.           |
| Ubuntu Server 26.04.1              | Administración Linux, paquetes y servicios sin escritorio; alternativa Debian.                                   |
| Apache 2.4.66 y PHP 8.5.4          | Alojamiento de GLPI y TLS; Nginx sería una alternativa con configuración distinta.                               |
| GLPI 12.0.2 y MariaDB 11.8.6       | Gestión de incidencias e inventario con persistencia relacional; no requiere desarrollar una aplicación propia.  |
| Samba                              | Acceso SMB desde Windows y permisos Linux por grupos; más adecuado para carpetas compartidas que GLPI.           |
| WireGuard y Alpine                 | Túnel cifrado y cliente ligero para simular acceso externo; OpenVPN sería otra opción.                           |
| Suricata                           | Detección y bloqueo integrados en OPNsense; prueba controlada de ambos modos.                                    |
| GitHub, Markdown y MkDocs          | Seguimiento de cambios y documentación publicada por fases.                                                      |

La elección de las tecnologías se ha basado en su adecuación a los requisitos y a los recursos disponibles.

La segmentación mediante OPNsense permite aplicar una política común entre usuarios y servidores. Una única red plana dificultaría limitar el acceso a SSH y MariaDB desde los puestos ordinarios. El cortafuegos concentra el control de comunicaciones, mientras que los permisos de Linux, Samba y GLPI controlan qué puede hacer cada cuenta después de conectarse.

Se eligió una aplicación existente para evitar dedicar el proyecto al desarrollo de software. GLPI resuelve la gestión de incidencias e inventario y Samba conserva la organización documental habitual de una oficina Windows. Esta separación evita utilizar el gestor de incidencias como repositorio de expedientes. La base de datos local reduce la exposición de un servicio que solo necesita consultar la aplicación web.

WireGuard permite validar el acceso remoto sin publicar GLPI directamente en Internet. Limitar el túnel a HTTPS reduce los servicios alcanzables desde el exterior simulado. Suricata complementa el filtrado por puertos con inspección del tráfico. Las copias en soporte separado y las restauraciones de prueba permiten comprobar la recuperación de información ante errores o pérdidas del almacenamiento original.

## 5. Implementación y administración

Se prepararon las máquinas virtuales, interfaces, rutas y conectividad antes de instalar servicios. OPNsense dispone de 2 GB de RAM y 2 vCPU; Ubuntu de 3 GB y 2 vCPU. El cliente Alpine utiliza 512 MB. El anfitrión tiene 12 GB de RAM, Intel Core i7-1065G7 y SSD NVMe de 475 GB. La Entrega 3 documenta la viabilidad inicial y la Entrega 4 la instalación de Apache, PHP, MariaDB, GLPI y Samba.

GLPI se instaló mediante consola tras una incidencia de inicialización. MariaDB conserva usuarios, tickets y activos; la cuenta de aplicación tiene acceso a su base de datos y el servicio escucha en 127.0.0.1. Se verificó la persistencia de un ticket, un activo y su relación tras reiniciar.

![E3-VMnet3](imagenes/memoria-final/E3-VMnet3.png)

**Entrega 3 — Configuración de VMnet3: red de servidores sin DHCP de VMware ni adaptador directo del anfitrión.**

Apache recibe las peticiones del navegador y ejecuta la aplicación mediante PHP. GLPI consulta MariaDB con una cuenta de aplicación limitada a su base de datos; el cliente no necesita conectarse directamente al puerto 3306. La persistencia comprobada tras reiniciar permite distinguir una instalación accesible de una aplicación que conserva sus datos correctamente.

![E4-07](imagenes/memoria-final/E4-07.png)

**E4-07 — Servicio MariaDB activo y versión instalada durante la implantación inicial.**

![E5-35.4](imagenes/memoria-final/E5-35.4.png)

**E5-35.4 — Ticket y activo ficticios en GLPI.**

### 5.1. Organización de usuarios y documentación

| **Perfil** | **GLPI**                                                     | **Samba**                                    |
|------------|--------------------------------------------------------------|----------------------------------------------|
| Fiscal     | Interfaz simplificada; tickets según permisos                | General y Fiscal                             |
| Laboral    | Interfaz simplificada; tickets según permisos                | General y Laboral                            |
| Dirección  | Interfaz estándar; sin administración de perfiles            | General, Confidencial, Fiscal y Laboral      |
| Técnico    | Gestión de tickets y activos; sin administración de perfiles | No se ha validado un perfil Samba específico |

Los permisos de Samba se aplican mediante grupos y directorios propiedad de root con modo 2770 (setgid). Se verificó el acceso cruzado denegado entre fiscal y laboral y el acceso de dirección. Las cuentas Samba sin necesidad de consola tienen shell nologin. La administración del sistema se realiza mediante una cuenta separada.

![E5-09](imagenes/memoria-final/E5-09.png)

**E5-09 — Acceso laboral denegado al usuario fiscal.**

![E4-16](imagenes/memoria-final/E4-16.png)

**E4-16 — Política inicial de OPNsense, anterior a la revisión de IPv6 y a la incorporación de HTTPS y VPN.**

## 6. Seguridad y recuperación

| **Flujo**                         | **Política definitiva**                      |
|-----------------------------------|----------------------------------------------|
| LAN → Ubuntu TCP 80/443           | Permitido; HTTP redirige a HTTPS             |
| LAN → Ubuntu TCP 445              | Permitido; permisos Samba controlan archivos |
| 192.168.10.2 → Ubuntu TCP 22      | Permitido; otros orígenes LAN denegados      |
| LAN → servidores, resto IPv4      | Bloqueado                                    |
| WAN simulada → OPNsense UDP 51820 | Permitido para WireGuard                     |
| VPN 10.10.30.2 → Ubuntu TCP 443   | Permitido; resto IPv4 bloqueado              |
| MariaDB TCP 3306                  | Escucha local; acceso remoto denegado        |
| IPv6                              | Regla general de autorización deshabilitada  |

El filtrado por IP no sustituye la autenticación individual. Se mantiene la salida necesaria de Ubuntu para actualizaciones, DNS y sincronización horaria. La regla de bloqueo hacia servidores precede a la autorización general IPv4 de LAN.

![E5-18](imagenes/memoria-final/E5-18.png)

**E5-18 — Registro de SSH permitido y bloqueado.**

### 6.1. Bastionado y registros

Apache utiliza HTTPS con certificado autofirmado de laboratorio, confiado explícitamente en el cliente, TLS 1.2/1.3 y redirección HTTP. Se redujo la información expuesta por Apache, se deshabilitó TRACE y se añadieron cabeceras de seguridad. SSH restringe el acceso a la cuenta administrativa, impide acceso root y contraseñas vacías, y limita los intentos de autenticación. La autenticación mediante contraseña permanece habilitada.

Samba exige firma y utiliza SMB2/3, sin acceso invitado. Se revisaron actualizaciones, servicios activos, puertos y registros de Apache, GLPI, SSH, Samba, MariaDB y OPNsense. No se implantó un SIEM ni se acredita centralización completa.

![E5-22](imagenes/memoria-final/E5-22.png)

**E5-22 — Acceso HTTPS a GLPI.**

### 6.2. Acceso remoto mediante VPN

WireGuard establece un túnel entre Alpine y OPNsense. El cliente se instaló en disco para conservar configuración y claves, y se verificó el arranque automático. Las reglas permiten exclusivamente HTTPS al servidor desde la VPN; se comprobaron denegaciones de HTTP, SSH, SMB y MariaDB.

![E5-26.5](imagenes/memoria-final/E5-26.5.png)

**E5-26.5 — Establecimiento del túnel WireGuard.**

![E5-28.1](imagenes/memoria-final/E5-28.1.png)

**E5-28.1 — Restricción de acceso remoto.**

### 6.3. Detección y prevención de intrusiones

Suricata se configuró en LAN y se verificó una regla personalizada en modo alerta y posteriormente bloqueo Netmap IPS. La regla temporal de bloqueo se deshabilitó al finalizar la prueba, manteniendo el IPS activo. El ensayo no demuestra detección universal de ataques: el escaneo inicial no generó la alerta esperada y se recurrió a tráfico controlado para comprobar ambos modos.

![E5-50.4](imagenes/memoria-final/E5-50.4.png)

**E5-50.4 — Registro de bloqueo IPS.**

### 6.4. Copias y restauración

Se utilizó un USB de 64 GB para separar las copias del almacenamiento original. Se generaron archivos de Samba conservando permisos y atributos, volcado lógico de MariaDB, archivos y configuración de GLPI y configuración de Ubuntu. OPNsense se exportó manualmente en XML. Un script y un temporizador systemd automatizan las copias del servidor a las 02:00 con retención configurada de siete días; no se verificó un ciclo completo de siete días.

![E5-44.2](imagenes/memoria-final/E5-44.2.png)

**E5-44.2 — Verificación de copias.**

La restauración se realizó en ubicaciones independientes: documentos con comparación SHA-256 y permisos, base de datos glpi_restauracion con comprobación de tablas e integridad y archivos de GLPI con verificación de contenido. Se valida recuperación de datos, no reconstrucción integral de todos los servicios desde cero. Evidencias E5-40 a E5-47.

![E5-45](imagenes/memoria-final/E5-45.png)

**E5-45 — Restauración de documentos.**

## 7. Planificación, desviaciones e incidencias

| **Fase**                               | **Resultado**                                                              |
|----------------------------------------|----------------------------------------------------------------------------|
| **Desviación**                         | **Motivo y efecto**                                                        |
| 16 octubre · E1                        | Propuesta y alcance                                                        |
| 25 octubre · E2                        | Requisitos, arquitectura, riesgos y pruebas previstas                      |
| 8 noviembre · E3                       | Laboratorio y repositorio                                                  |
| 25 noviembre · E4                      | Servicios, permisos y filtrado inicial                                     |
| 9 diciembre · E5                       | Seguridad, recuperación y 17 pruebas finales                               |
| 14 diciembre · memoria                 | Síntesis y evaluación global                                               |
| 10.10.10/20 → 192.168.10/20            | Adaptación al laboratorio; se mantiene separación lógica.                  |
| File Browser previsto → Samba y GLPI   | Separar expedientes de incidencias e inventario; incorporar base de datos. |
| OPNsense 3 → 2 GB                      | Reducir presión de RAM del anfitrión; inicialmente alcanzó 96 %.           |
| General/Confidencial → cuatro carpetas | Responder a separación fiscal y laboral.                                   |
| VPN e IDS/IPS incorporados             | Ampliación del alcance y validación de seguridad.                          |

El almacenamiento inicial de unos 39 GB libres aumentó a 271 GB tras retirar máquinas antiguas. La reducción de RAM de OPNsense permitió continuar con el laboratorio; la medición final de OPNsense fue 45,94 % de su memoria asignada, no del anfitrión. La tabla recoge los hitos establecidos en la planificación inicial.

La planificación inicial priorizaba la segmentación, la aplicación y la recuperación de datos. La preparación del laboratorio permitió resolver primero las restricciones de almacenamiento y memoria; después se abordaron los servicios y finalmente las pruebas de seguridad. Esta secuencia evitó diagnosticar problemas de aplicación sobre una red todavía sin validar. La ampliación de VPN e IDS/IPS se incorporó una vez disponibles los servicios básicos, sin sustituir las pruebas previstas inicialmente.

La revisión docente de la cuarta entrega tuvo consecuencias concretas: se añadieron carpetas Fiscal y Laboral, se comprobó SSH desde un segundo origen y se deshabilitó la autorización general IPv6. Estas modificaciones se verificaron en la quinta entrega. No se dispone de un registro horario completo para calcular desviaciones de esfuerzo o duración; la valoración se basa en los hitos y resultados documentados.

### 7.1. Incidencias y soluciones

| **Incidencia**                       | **Solución y comprobación**                                                   |
|--------------------------------------|-------------------------------------------------------------------------------|
| Conectividad y DNS iniciales         | Revisión de reglas, rutas y resolución; actualizaciones verificadas (E3).     |
| Windows sin ruta a servidores        | Ruta vía OPNsense; conectividad y SSH comprobados (E3).                       |
| GLPI 404/500 e inicialización BD     | Ajustes Apache y reescritura; instalación por consola (E4).                   |
| php-imap no disponible               | Extensión opcional omitida; GLPI operativo (E4).                              |
| Samba: /svr/ en vez de /srv/         | Diagnóstico de registros y strace; corrección y acceso verificado (E5-13,38). |
| IPv6 permisivo                       | Deshabilitar regla general y revisar rutas (E5-14,15,19).                     |
| Alpine Live pierde configuración     | Instalación permanente; persistencia comprobada (E5-24,26).                   |
| WireGuard no arranca automáticamente | Registro del servicio y actualización OpenRC; reinicio correcto (E5-26).      |
| Escaneo no genera alerta Suricata    | Regla controlada de alerta y bloqueo (E5-49,50).                              |
| Advertencias PHP PCRE JIT            | Revisión; GLPI operativo, advertencia no resuelta (E5-37).                    |

El seguimiento de incidencias permitió distinguir errores de configuración, restricciones de recursos y limitaciones de las pruebas. No se atribuye una causa definitiva al fallo inicial de OpenRC más allá de la corrección comprobada.

## 8. Evaluación de requisitos y pruebas

Los nueve requisitos identificados en la Entrega 2 se relacionan con las pruebas finales de la Entrega 5. El cumplimiento se refiere al prototipo y a las condiciones de ensayo documentadas.

| **ID**     | **Requisito**                               | **Pruebas / evidencias**    | **Estado**                |
|------------|---------------------------------------------|-----------------------------|---------------------------|
| RF-01      | Acceso autenticado                          | P-04 · E5-33,34             | Verificado en laboratorio |
| RF-02      | Perfiles diferenciados                      | P-04 · E5-33,34             | Verificado en laboratorio |
| RF-03      | Tickets y activos                           | P-05 · E5-35,36             | Verificado en laboratorio |
| RF-04      | Persistencia MariaDB                        | P-05 · E5-35,36             | Verificado en laboratorio |
| RS-01      | Separación mediante firewall                | P-03,10 · E5-16–19,31       | Verificado en laboratorio |
| RS-02      | Web autorizado y administración restringida | P-01,02,10 · E5-16–23       | Verificado en laboratorio |
| RS-03      | Registro de decisiones                      | P-02,10,17 · E5-17,18,37–39 | Verificado en laboratorio |
| RS-04      | Copias y restauración                       | P-06,11,15 · E5-40–47       | Verificado en laboratorio |
| RS-05      | Bastionado básico                           | P-07,17 · E5-29–32,37–39    | Verificado en laboratorio |
| Ampliación | Permisos departamentales                    | P-08,09 · E5-08–13          | Verificado en laboratorio |
| Ampliación | IPv6                                        | P-12 · E5-14,15,19          | Verificado en laboratorio |
| Ampliación | VPN                                         | P-13,14 · E5-24–28          | Verificado en laboratorio |
| Ampliación | IDS/IPS                                     | P-16 · E5-48–51             | Verificado en laboratorio |

Los nueve requisitos iniciales cuentan con evidencias favorables dentro del alcance del laboratorio. La comprobación de copias no equivale a recuperación completa ante desastre, y el ensayo de IDS/IPS no equivale a una auditoría de seguridad exhaustiva.

### 8.1. Plan de pruebas final

| **Prueba** | **Procedimiento / esperado**                                            | **Resultado obtenido**                                                                                                        | **Evidencia**                |
|------------|-------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|------------------------------|
| P-01       | Acceder por HTTPS / Acceso correcto                                     | Acceso correcto a GLPI mediante HTTPS, certificado autofirmado reconocido como confiable por el cliente y respuesta HTTP 200. | E5-20 a E5-23                |
| P-02       | SSH no autorizado / Bloqueo registrado                                  | Conexión desde 192.168.10.3 bloqueada y registrada en OPNsense.                                                               | E5-17, E5-18                 |
| P-03       | Conectar a TCP/3306 / Denegado                                          | Acceso remoto denegado. MariaDB escucha únicamente en 127.0.0.1.                                                              | E5-19, E5-31                 |
| P-04       | Probar cuentas y perfiles / Permisos por rol                            | Autenticación y restricciones de acceso verificadas para los cuatro perfiles de GLPI.                                         | E5-33, E5-34                 |
| P-05       | Crear ticket y activo; reiniciar / Datos conservados                    | Ticket, activo y relación entre ambos conservados tras el reinicio.                                                           | E5-35, E5-36                 |
| P-06       | Restaurar datos ficticios / Datos recuperados                           | Documentos y datos recuperados en un entorno independiente, conservando su integridad.                                        | E5-45 a E5-47                |
| P-07       | Revisar puertos y servicios / Solo necesarios                           | Servicios necesarios operativos y puertos revisados. Acceso remoto a MariaDB restringido.                                     | E5-29 a E5-32                |
| P-08       | Acceso fiscal y laboral cruzado / Fiscal permitido; laboral denegado    | El usuario fiscal1 accede a Fiscal y tiene denegado el acceso a Laboral.                                                      | E5-08, E5-09                 |
| P-09       | Acceso laboral y fiscal cruzado / Laboral permitido; fiscal denegado    | El usuario laboral1 accede a Laboral y tiene denegado el acceso a Fiscal.                                                     | E5-10, E5-11                 |
| P-10       | SSH autorizado y no autorizado / Permiso y bloqueo                      | Acceso permitido desde 192.168.10.2 y bloqueado desde 192.168.10.3. Ambos eventos registrados.                                | E5-16 a E5-18                |
| P-11       | Restaurar documentos y aplicación / Recuperación verificable            | Documentos, base de datos y archivos de GLPI recuperados y comprobados mediante pruebas de integridad.                        | E5-45 a E5-47                |
| P-12       | Revisar reglas y tráfico / Sin vías no autorizadas                      | Regla general IPv6 deshabilitada. Ausencia de direccionamiento y rutas IPv6 hacia otras redes en los elementos comprobados.   | E5-14, E5-15, E5-19          |
| P-13       | Conectar desde red externa / Túnel operativo                            | Túnel WireGuard establecido desde la red externa simulada y arranque automático verificado.                                   | E5-24 a E5-26                |
| P-14       | Probar recursos permitidos y restringidos / Filtrado correcto           | HTTPS permitido. HTTP, SSH, SMB y MariaDB bloqueados y registrados.                                                           | E5-27, E5-28                 |
| P-15       | Verificar ejecución y retención de copias / Copias íntegras             | Copias generadas y verificadas. Automatización diaria y retención de siete días configuradas.                                 | E5-40 a E5-44                |
| P-16       | Generar tráfico de prueba / Detección y bloqueo                         | Detección en modo IDS y bloqueo efectivo en modo IPS, con registro de ambos eventos.                                          | E5-48 a E5-51                |
| P-17       | Revisar logs y bastionado / Eventos interpretados y medidas verificadas | Registros analizados y medidas de bastionado aplicadas y comprobadas.                                                         | E5-29 a E5-32, E5-37 a E5-39 |

Fuente: Entrega 5, apartado 11. Las 17 pruebas documentadas presentan resultados favorables para los escenarios descritos. Las evidencias mantienen su numeración original.

### 8.2. Evaluación de objetivos específicos

OE-01: alcanzado mediante segmentación y pruebas de filtrado P-02, P-03 y P-10.

OE-02: alcanzado mediante autenticación, perfiles y persistencia P-04 y P-05.

OE-03: alcanzado para las cuentas de prueba mediante P-08 y P-09.

OE-04: alcanzado en el escenario simulado mediante P-01, P-10, P-12 a P-14 y P-17.

OE-05: alcanzado para la recuperación de datos mediante P-06, P-11 y P-15; retención configurada, no observada durante siete días.

OE-06: alcanzado mediante P-16 y la documentación de las cinco fases; no equivale a una evaluación exhaustiva de amenazas.

## 9. Integración de conocimientos de ASIR

| **Ámbito formativo**                                 | **Aplicación en el proyecto**                                                                           |
|------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| Planificación y administración de redes              | Direccionamiento, rutas, segmentación y filtrado.                                                       |
| Implantación y administración de sistemas operativos | Virtualización, Linux, usuarios, grupos, permisos y servicios systemd.                                  |
| Gestión y administración de bases de datos           | MariaDB, privilegios, persistencia, volcado y restauración.                                             |
| Implantación de aplicaciones web                     | Apache, PHP, GLPI, HTTPS y resolución de errores.                                                       |
| Servicios de red e Internet                          | DNS, SSH, SMB, NAT y VPN.                                                                               |
| Seguridad y alta disponibilidad                      | Mínimo privilegio, bastionado, registros, IDS/IPS y recuperación; alta disponibilidad fuera de alcance. |
| Fundamentos de hardware                              | Dimensionamiento, consumo de RAM y almacenamiento.                                                      |
| Lenguajes de marcas y gestión de información         | Markdown, documentación web y configuración XML/YAML.                                                   |

El carácter integrador se observa en las dependencias entre servicios: GLPI necesita servidor web y base de datos, los usuarios acceden a través del firewall, los permisos protegen los documentos y las copias permiten recuperar información. La experiencia profesional en seguridad perimetral aporta un enfoque de validación de reglas mediante pruebas positivas, negativas y registros.

## 10. Limitaciones y propuestas de mejora

El laboratorio no reproduce la concurrencia de 18 empleados ni dispone de redundancia de servidor, firewall o almacenamiento. El certificado es autofirmado, la WAN es simulada y las copias se conservan en un único soporte USB. No se han medido tiempos de recuperación, carga sostenida ni resistencia frente a un conjunto amplio de amenazas. No se ha certificado cumplimiento del RGPD o LOPDGDD.

### 10.1. Mejoras propuestas

| **Prioridad** | **Mejora y finalidad**                                                                        |
|---------------|-----------------------------------------------------------------------------------------------|
| Alta          | Copias 3-2-1, cifrado y copia externa; probar restauración integral y medir RPO/RTO.          |
| Alta          | Certificados de confianza corporativa, gestión de claves y autenticación reforzada.           |
| Alta          | Separar administración de usuarios mediante una red dedicada; revisar accesos periódicamente. |
| Media         | Monitorización centralizada, alertas y ajuste de firmas Suricata.                             |
| Media         | Dimensionamiento con carga representativa de 18 usuarios y redundancia según necesidades.     |
| Media         | Procedimientos de altas/bajas, revisión de permisos y política de protección de datos.        |

Estas actuaciones son propuestas futuras, no funcionalidades ya implantadas. La viabilidad económica de un despliegue real requeriría presupuesto de hardware, mantenimiento, soporte y almacenamiento; no se dispone de precios verificados para cuantificarlo.

### 10.2. Viabilidad y protección de datos

La solución es viable como prototipo con los recursos disponibles, pero el funcionamiento simultáneo de 18 puestos no se ha ensayado. En una implantación real habría que dimensionar servidor, almacenamiento, red y soporte según carga y necesidades de continuidad. El uso de componentes de código abierto reduce la dependencia de licencias de servidor, pero no elimina los costes de hardware, administración, mantenimiento, formación y respaldo. La estimación económica detallada queda fuera del alcance del proyecto.

En una asesoría, la documentación fiscal y laboral requiere controlar quién puede acceder a cada expediente. Los grupos departamentales, el cifrado de comunicaciones, la restricción de administración y las copias verificadas son medidas técnicas que contribuyen a la confidencialidad, integridad y disponibilidad. Para un entorno real quedarían pendientes políticas de conservación, revisión de permisos, gestión de incidentes y evaluación de riesgos conforme al RGPD y la LOPDGDD. Las pruebas se realizaron con datos ficticios.

## 11. Conclusiones

El proyecto ha alcanzado el objetivo de construir y validar un prototipo que responde a las necesidades principales de la asesoría: separar usuarios y servidores, restringir comunicaciones, proteger documentación departamental y gestionar incidencias e inventario. La incorporación de HTTPS, WireGuard, Suricata y copias verificadas amplía la protección y la capacidad de recuperación previstas inicialmente.

Las dificultades más relevantes fueron el consumo de memoria, la configuración de rutas, las dependencias de GLPI, los permisos de Samba y la persistencia del cliente VPN. Su resolución exigió comprobar registros y repetir pruebas, en lugar de limitarse a instalar servicios. La revisión docente permitió corregir la organización documental, validar SSH desde un origen no autorizado y cerrar la regla IPv6 permisiva.

La principal aportación personal del proyecto es aplicar conjuntamente conocimientos de administración de sistemas y seguridad perimetral a un caso empresarial concreto. El resultado demuestra la integración funcional de los componentes en el laboratorio; para producción sería necesario ampliar las pruebas, la disponibilidad y los procedimientos de operación y recuperación.

Desde mi perspectiva, el aprendizaje más relevante ha sido comprobar que la seguridad depende de la interacción entre las distintas capas. Una regla de firewall puede permitir el acceso a un servicio sin que ello deba conceder acceso a todos sus datos. Del mismo modo, un servicio activo no demuestra por sí solo que sus permisos, persistencia o recuperación funcionen correctamente. Por ello, las pruebas positivas y negativas y la consulta de registros han sido necesarias para valorar el resultado.

La experiencia en seguridad perimetral me ha permitido aplicar un método de trabajo basado en identificar origen, destino y servicio, comprobar la política y contrastar el resultado con los registros. El proyecto ha ampliado ese enfoque a la administración Linux, la aplicación web, la base de datos y la recuperación de información. Si se trasladara la solución a una asesoría real, priorizaría la restauración integral, la separación de la administración y la evaluación de carga antes de incorporar usuarios y datos reales.

## 12. Fuentes y documentación

Documentación primaria del proyecto: las cinco entregas publicadas contienen configuraciones, capturas, incidencias y pruebas. Se mantienen como registro de la evolución del trabajo.

![E5-52](imagenes/memoria-final/E5-52.png)

**E5-52 — Publicación en GitHub Pages.**

Entrega 1. Propuesta inicial: <https://jcondeb.github.io/PIMAS-ASIR/entrega-1/>

Entrega 2. Análisis y diseño: <https://jcondeb.github.io/PIMAS-ASIR/entrega-2/>

Entrega 3. Preparación del entorno: <https://jcondeb.github.io/PIMAS-ASIR/entrega-3/>

Entrega 4. Implementación de servicios y seguridad: <https://jcondeb.github.io/PIMAS-ASIR/entrega-4/>

Entrega 5. Seguridad, bastionado y verificación: <https://jcondeb.github.io/PIMAS-ASIR/entrega-5/>

Repositorio y fuentes Markdown: <https://github.com/JCondeB/PIMAS-ASIR>

## Referencias técnicas de consulta

OPNsense: <https://docs.opnsense.org/>

Ubuntu Server: <https://documentation.ubuntu.com/server/>

GLPI: <https://glpi-project.org/>

MariaDB: <https://mariadb.com/kb/en/>

Samba: <https://www.samba.org/>

Apache HTTP Server: <https://httpd.apache.org/docs/>

WireGuard: <https://www.wireguard.com/>

Suricata: <https://docs.suricata.io/>

MkDocs: <https://www.mkdocs.org/>

Las referencias técnicas corresponden a documentación general de los productos utilizados. Los procedimientos concretos y los resultados de las pruebas se documentan en las cinco entregas enlazadas anteriormente.
