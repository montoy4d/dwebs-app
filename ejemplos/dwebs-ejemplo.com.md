# ejemplo.com

Informe de dwebs. Consulta del 28 de diciembre de 2026, 01:14 UTC.

**La protección de Cloudflare tiene un hueco en dev.ejemplo.com.**

- Hallazgos: 39, de 13 servicios
- Por revisar: 9
- Sin dato: 1

## Por revisar

1. **02.8 Certificados permitidos.** Publicar un registro CAA con las autoridades que de verdad emiten certificados para el dominio.
2. **03.3 DMARC.** Publicar un registro DMARC. Conviene empezar con p=none, leer los informes unas semanas y subir después a quarantine o reject.
3. **05.4 De pruebas, probable.** Poner los entornos de prueba detrás de una VPN o de un acceso con usuario, y sin datos reales.
4. **06.2 Fuera del CDN.** Pasar esos nombres por el CDN o aceptar solo sus IP en el servidor. Si la IP ya se conoce, conviene cambiarla después.
5. **07.1 Puertos abiertos.** Cerrar en el firewall los puertos de bases de datos y administración, o dejarlos solo para una VPN o unas pocas IP.
6. **10.3 CSP.** Enviar una Content-Security-Policy. Primero en modo de solo informe, para ver qué bloquearía sin romper el sitio.
7. **10.4 Marcos.** Añadir frame-ancestors 'none' a la CSP, o 'self' si el propio sitio usa marcos.
8. **12.1 robots.txt.** No nombrar rutas privadas en robots.txt, porque cualquiera puede leerlo. Se protegen con un acceso.
9. **12.2 security.txt.** Publicar /.well-known/security.txt con un contacto y una fecha de caducidad, para que quien encuentre un fallo sepa a quién escribir.

## A dónde llega cada nombre

| Nombre | Delante | Llega a |
| --- | --- | --- |
| ejemplo.com | Cloudflare | IP oculta |
| www&#46;ejemplo.com | Cloudflare | IP oculta |
| dev.ejemplo.com | Nadie | 203.0.113.10. Fuera del CDN |
| mx.ejemplo.com | Nadie | 198.51.100.25. Servidor de correo |
| tienda.ejemplo.com | Cloudflare | IP oculta |

## 01 Registro

Muestra en qué empresa se registró el dominio, cuándo se creó y cuándo vence. Se consulta por RDAP, el sistema que reemplazó a WHOIS. dwebs no lee el nombre del titular.

**El dominio lleva registrado más de 7 años.** Esa fecha no cambia cuando el dominio se vende, así que el dueño de hoy puede ser otro.

### 01.1 Dominio registrado

- ejemplo.com

Certeza: visto. Fuente: RDAP.

### 01.2 Empresa de registro

- Registrador Ejemplo S.A.

Certeza: visto. Fuente: RDAP.

### 01.3 Creación

- 14 de marzo de 2019

Certeza: visto. Fuente: RDAP.

### 01.4 Vencimiento

- 14 de marzo de 2028

Certeza: visto. Fuente: RDAP.

## 02 DNS

Lee los registros que convierten el nombre en direcciones y los que indican sus servidores de nombres y correo. Incluye A, AAAA, CNAME, NS, MX, TXT, SOA, CAA y DNSSEC.

**Cualquier autoridad puede emitir certificados para este dominio.** Un registro CAA dejaría solo a las que el dueño elija. Sin él, quien logre validar el dominio puede pedir el certificado donde quiera.

### 02.1 Direcciones IPv4

- 104.16.1.1
- 104.16.2.1

Certeza: visto. Fuente: Registro A.

### 02.4 Servidores de nombres

- ada.ns.cloudflare.com.
- bob.ns.cloudflare.com.

Certeza: visto. Fuente: Registro NS.

### 02.5 Servidores de correo

- 10 mx.ejemplo.com.

Certeza: visto. Fuente: Registro MX.

### 02.8 Certificados permitidos, por revisar

- No hay registro: cualquier autoridad puede emitir

Certeza: visto. Fuente: Registro CAA.

## 03 Correo

Comprueba si un tercero podría enviar correo que parezca salir de este dominio. Lo deciden tres reglas publicadas en DNS: SPF, DKIM y DMARC.

**Un tercero podría enviar correo que parezca salir de este dominio.** DMARC solo observa: no pide rechazar los mensajes falsos, así que cada proveedor decide si el correo falso llega o no.

### 03.1 SPF

- v=spf1 mx -all

Certeza: visto. Fuente: Registro TXT.

### 03.2 DKIM

- Selector default, RSA de 2048 bits

Certeza: visto. Fuente: Registro TXT en \_domainkey.

### 03.3 DMARC, por revisar

- v=DMARC1; p=none
- Observa, no pide rechazar

Certeza: visto. Fuente: Registro TXT en \_dmarc.ejemplo.com.

### 03.4 Dónde recibe el correo

- mx.ejemplo.com

Certeza: visto. Fuente: Registro MX.

## 04 Red

Identifica a quién pertenece cada IP, en qué red está y dónde se ubica. Los datos salen del registro oficial de cada región, RDAP, y de una base de ubicación que vive en dwebs. Cada red tiene un número propio, el ASN.

Ubicación aproximada a la ciudad. Fuente: DB-IP.

**El servidor de dev.ejemplo.com está en la red de Proveedor Ejemplo S.A., en Ecuador.** Hay 2 servidores propios a la vista. Si llega un ataque desde alguna de estas IP, el contacto de abuso de su ficha es a quien hay que escribir.

### 04.1 Red de cada IP

- 104.16.1.1, AS13335 CLOUDFLARENET
- 104.16.2.1, AS13335 CLOUDFLARENET

Certeza: visto. Fuente: Team Cymru.

### 04.4 Servidor a la vista

- 203.0.113.10
- dev.ejemplo.com
- Empresa: Proveedor Ejemplo S.A., AS64500. Visto. Fuente: RDAP de LACNIC
- Bloque: 203.0.113.0/24. Asignado el 11 de abril de 2019
- Nombre inverso: vps-10.proveedor.example. Visto. Fuente: registro PTR
- Contacto de abuso: abuse&#64;proveedor.example. Visto. Fuente: RDAP de LACNIC
- Ubicación: Quito, Ecuador. Inferido. Fuente: DB-IP

Certeza: visto. Fuente: RDAP de LACNIC, DNS, DB-IP.

### 04.5 Servidor a la vista

- 198.51.100.25
- mx.ejemplo.com
- Empresa: Otro Hosting LLC, AS64511. Visto. Fuente: RDAP de ARIN
- Bloque: 198.51.100.0/24. Asignado el 2 de marzo de 2015
- Nombre inverso: mail.otrohosting.example. Visto. Fuente: registro PTR
- Contacto de abuso: abuse&#64;otrohosting.example. Visto. Fuente: RDAP de ARIN
- Ubicación: Miami, Estados Unidos. Inferido. Fuente: DB-IP

Certeza: visto. Fuente: RDAP de ARIN, DNS, DB-IP.

## 05 Subdominios

Encuentra otros nombres del dominio y separa los activos de los que ya no lo están. Salen de los certificados, de cinco colecciones públicas, del DNS y de unos doscientos nombres habituales. Si el DNS responde a cualquier nombre, dwebs abre la portada de cada candidato y la compara con la de uno inventado.

**dev.ejemplo.com parece un entorno de pruebas accesible desde internet.** La única pista es el nombre. Si acierta, pregunta quién necesita verlo desde internet: en esos sitios suelen quedar claves de ejemplo y versiones viejas.

### 05.1 Nombres encontrados

- 4 activos
- 2 inactivos

Certeza: visto. Fuente: Certificate Transparency, crt.sh, THC.

### 05.2 Activos

- www&#46;ejemplo.com
- dev.ejemplo.com
- mx.ejemplo.com
- tienda.ejemplo.com

Certeza: visto. Fuente: Certificate Transparency, crt.sh, THC y DNS.

### 05.4 De pruebas, probable, por revisar

- dev.ejemplo.com

Certeza: inferido. Fuente: Su nombre.

### 05.8 Inactivos

- blog.ejemplo.com, sin dirección pública
- viejo.ejemplo.com, sin dirección pública

Certeza: visto. Fuente: Certificate Transparency, crt.sh, THC y DNS.

## 06 Cobertura del CDN

Señala qué nombres pasan por el CDN y cuáles apuntan directo a un servidor. Un CDN como Cloudflare se coloca delante y oculta la IP. Basta un nombre fuera para perder esa protección.

**La protección de Cloudflare tiene un hueco en dev.ejemplo.com.** Quien encuentre ese nombre le habla directo al servidor y Cloudflare ni se entera. Falta saber si el sitio principal vive en la misma máquina: desde fuera no se ve.

### 06.1 Detrás de un CDN

- ejemplo.com, Cloudflare
- www&#46;ejemplo.com, Cloudflare
- tienda.ejemplo.com, Cloudflare

Certeza: visto. Fuente: Rangos publicados y CNAME.

### 06.2 Fuera del CDN, por revisar

- dev.ejemplo.com en 203.0.113.10

Certeza: visto. Fuente: Rangos publicados y CNAME.

### 06.3 Correo, fuera del CDN

- mx.ejemplo.com en 198.51.100.25

Certeza: visto. Fuente: Rangos publicados y CNAME. Es normal en un servidor de correo.

## 07 Puertos conocidos

Muestra puertos que Shodan ya encontró abiertos en la IP. dwebs no escanea. El dato puede tener hasta una semana.

**Puede haber una base de datos expuesta a internet.** El 3306 es el puerto de siempre de MySQL o MariaDB y casi nunca hay razón para que lo vea internet. Shodan lo encontró abierto, pero no cuenta si pide contraseña ni si hoy sigue igual.

### 07.1 Puertos abiertos, por revisar

- 203.0.113.10 \(dev.ejemplo.com\), 22 SSH, 80 HTTP, 443 HTTPS, 3306 MySQL
- 198.51.100.25 \(mx.ejemplo.com\), 25 SMTP, 993 IMAPS

Certeza: visto. Fuente: Shodan InternetDB, puede tener una semana.

## 08 Alojamiento

Estima si el sitio vive en un hosting compartido, un VPS o una plataforma. Desde fuera no se puede confirmar. Se muestran los indicios.

**dev.ejemplo.com probablemente está en un servidor propio.** No tiene pinta de hosting compartido. Si es así, actualizar el sistema le toca a quien lleva el sitio. Mira qué puertos dejó abiertos.

### 08.1 Alojamiento del sitio

- Oculto detrás de Cloudflare

Certeza: sin dato. Fuente: Rangos y CNAME.

### 08.2 Tipo de servidor

- dev.ejemplo.com, VPS o dedicado, probable

Certeza: inferido. Fuente: DNS inverso, red y puertos.

### 08.3 Indicios

- dev.ejemplo.com, su DNS inverso es vps-10.proveedor.example
- dev.ejemplo.com, tiene SSH en el puerto 22

Certeza: visto. Fuente: Shodan, Team Cymru y PTR.

## 09 TLS

Revisa el certificado que cifra la conexión y las versiones de TLS que acepta el servidor. Los nombres que cubre a veces revelan otros sitios del mismo dueño.

### 09.1 Vence

- 2027-02-20, quedan 54 días

Certeza: visto. Fuente: Certificado.

### 09.3 Validez

- El navegador lo acepta

Certeza: visto. Fuente: Conexión al 443.

### 09.4 Nombres que cubre

- ejemplo.com
- \*.ejemplo.com

Certeza: visto. Fuente: Certificado.

### 09.5 Versiones

- TLS 1.2, TLS 1.3

Certeza: visto. Fuente: Conexión al 443.

## 10 Cabeceras

Lee las instrucciones de seguridad que el servidor envía al navegador con cada página. HSTS obliga a usar HTTPS. CSP limita qué código puede ejecutar la página.

**El sitio obliga a usar HTTPS, pero no limita qué código ejecuta la página.** Falta CSP. Si un día alguien logra meter código en la página, el navegador lo ejecutará sin hacer preguntas. dwebs no ha visto que eso esté pasando.

### 10.1 Página leída

- https&#58;//ejemplo.com/, código 200

Certeza: visto. Fuente: Respuesta HTTP.

### 10.2 HSTS

- max-age=31536000

Certeza: visto. Fuente: Respuesta HTTP.

### 10.3 CSP, por revisar

- No la envía
- Limita qué código puede ejecutar la página

Certeza: visto. Fuente: Respuesta HTTP.

### 10.4 Marcos, por revisar

- No la envía
- Impide mostrar el sitio dentro de otro

Certeza: visto. Fuente: Respuesta HTTP.

## 11 Tecnologías

Reconoce con qué está hecho el sitio y a qué terceros llama, por las huellas de su portada. La abre en un navegador aislado, sin iniciar sesión ni pulsar nada. Lo que solo aparece en otras páginas queda fuera.

**El sitio usa WordPress, así que importa qué complementos tiene y si están al día.** En los gestores de contenidos, los fallos suelen entrar por los complementos y los temas. La versión que se ve puede estar cambiada a propósito.

### 11.1 Gestor de contenidos

- WordPress

Certeza: visto. Fuente: Portada en un navegador aislado. Pistas: etiqueta meta generator.

### 11.9 Alojamiento y CDN

- Cloudflare

Certeza: visto. Fuente: Portada en un navegador aislado. Pistas: cabecera server.

## 12 Archivos declarados

Lee robots.txt y security.txt, dos archivos que el sitio publica a propósito. El primero orienta a los buscadores. El segundo dice a quién avisar de un fallo.

**robots.txt da a conocer una ruta que parece privada.** El archivo pide a los buscadores que no entren en /panel/ y, de paso, le cuenta a todo el mundo que existe. dwebs no la abre.

### 12.1 robots.txt, por revisar

- Pide no indexar /panel/

Certeza: visto. Fuente: robots.txt.

### 12.2 security.txt, por revisar

- No existe

Certeza: visto. Fuente: security.txt.

## 13 WAF

Reconoce el filtro que bloquea peticiones maliciosas antes de la aplicación. En una visita normal solo se ven sus rastros. dwebs no envía cargas de ataque.

**Hay un filtro delante del sitio: Cloudflare.** Dejó sus rastros en la respuesta. Qué reglas tiene puestas y si frenaría un ataque de verdad no se ve en una visita normal.

### 13.1 Filtro

- Cloudflare

Certeza: visto. Fuente: cabecera cf-ray, cabecera server.

## Cómo leer este informe

- **Visto.** dwebs lo leyó directamente en la fuente que se indica.
- **Inferido.** Es una deducción a partir de otros datos. Conviene confirmarla.
- **Sin dato.** La fuente no respondió o no lo publica. No significa que no exista.
- **Por revisar.** Puede ser un problema, y alguien que conozca el sitio debería mirarlo.

dwebs consulta fuentes públicas y hace visitas normales a la portada. No prueba fallos, no adivina contraseñas y no envía ataques, así que este informe no reemplaza una prueba de seguridad. Muestra cómo se veía el dominio en la fecha indicada.

by **montoy4d**
