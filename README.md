<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-oscuro.png">
  <img src="assets/logo-claro.png" alt="dwebs" width="300">
</picture>

<br>

<a href="https://montoy4d.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/firma-oscuro.png">
    <img src="assets/firma-claro.png" alt="by montoy4d" width="116">
  </picture>
</a>

### Lo que cualquiera puede ver de tu dominio, en una sola consulta.

![Servicios](https://img.shields.io/badge/servicios-13-1a1a1e?style=flat-square)
![Cuenta](https://img.shields.io/badge/cuenta-opcional-1a1a1e?style=flat-square)
![Informe](https://img.shields.io/badge/informe-PDF%20%C2%B7%20MD%20%C2%B7%20JSON-1a1a1e?style=flat-square)
![Idiomas](https://img.shields.io/badge/ES%20%C2%B7%20EN-1a1a1e?style=flat-square)
![Código](https://img.shields.io/badge/c%C3%B3digo-cerrado-1a1a1e?style=flat-square)

**[Abrir dwebs](https://dwebs.montoy4d.com)** · [Servicios](#los-trece-servicios) · [Informe](#un-informe-para-cada-uso) · [Privacidad](#seguridad-y-privacidad) · [Contacto](#ideas-y-errores)

</div>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/capturas/portada-oscuro.png">
  <img src="assets/capturas/portada-claro.png" alt="dwebs: resultado de una consulta y su informe en PDF" width="100%">
</picture>

dwebs es una aplicación web que reúne el reconocimiento inicial de un dominio o subdominio: registro, DNS, correo, red, subdominios, CDN, puertos, alojamiento, TLS, cabeceras, tecnologías, archivos y WAF.

- **Una consulta, trece servicios.** Se acabó repartir el trabajo entre WHOIS, buscadores de certificados y detectores de tecnologías.
- **Cada dato con su fuente.** Sabes de dónde salió y si es algo visto, inferido o sin dato.
- **Con interpretación.** Los servicios explican qué significa lo que encontraron y qué conviene revisar después.

Sirve para el primer mapa de un pentest, para saber qué deja a la vista tu propio sitio y para aprender cómo se conecta un dominio.

> [!NOTE]
> Este repositorio presenta el proyecto. El código de dwebs no es público y no hay nada que instalar: se usa en **[dwebs.montoy4d.com](https://dwebs.montoy4d.com)**.

<br>

## Los trece servicios

Siete nunca tocan el sitio consultado. Los demás hacen visitas normales, como las de cualquier navegador.

| N.º | Servicio | Qué muestra | Contacto con el sitio |
| :-- | :-- | :-- | :-- |
| 01 | **Registro** | Dónde se registró el dominio, cuándo se creó y cuándo vence | Ninguno |
| 02 | **DNS** | Direcciones, servidores de nombres y de correo, CAA y DNSSEC | Ninguno |
| 03 | **Correo** | Si un tercero podría enviar correo en nombre del dominio, según SPF, DKIM y DMARC | Ninguno |
| 04 | **Red** | A quién pertenece cada IP, en qué red está y dónde se ubica, con mapa | Ninguno |
| 05 | **Subdominios** | Otros nombres del dominio, con los activos separados de los inactivos | Solo si el DNS no basta |
| 06 | **Cobertura del CDN** | Qué nombres pasan por el CDN y cuáles apuntan directo a un servidor | Ninguno |
| 07 | **Puertos conocidos** | Puertos que Shodan ya encontró abiertos | Ninguno |
| 08 | **Alojamiento** | Si parece un hosting compartido, un VPS o una plataforma | Ninguno |
| 09 | **TLS** | El certificado y las versiones de TLS que acepta el servidor | Visita normal |
| 10 | **Cabeceras** | Las instrucciones de seguridad que recibe el navegador, como HSTS y CSP | Visita normal |
| 11 | **Tecnologías** | Con qué está hecho el sitio y a qué terceros llama | Visita normal |
| 12 | **Archivos declarados** | Lo que publican `robots.txt` y `security.txt` | Visita normal |
| 13 | **WAF** | Los rastros del filtro que protege la aplicación | Visita normal |

dwebs **no envía cargas de ataque, no escanea puertos y no prueba contraseñas**.

## Hallazgos que se entienden

Cada hallazgo lleva un código para citarlo, su fuente y su nivel de certeza. La interpretación sale de reglas fijas, sin inteligencia artificial, y dice en qué hallazgos se apoya.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/capturas/hallazgo-oscuro.png">
  <img src="assets/capturas/hallazgo-claro.png" alt="Cobertura del CDN: un subdominio fuera de Cloudflare y su interpretación" width="100%">
</picture>

## A quién pertenece cada servidor

Los servidores que quedan a la vista tienen su ficha: empresa, bloque de red, nombre inverso, contacto de abuso y ubicación aproximada en el mapa.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/capturas/red-oscuro.png">
  <img src="assets/capturas/red-claro.png" alt="Servicio de red con el mapa y la ficha de un servidor" width="100%">
</picture>

## Un informe para cada uso

Guarda los hallazgos que te sirven, descarta el resto y descarga el informe, con o sin cuenta. Incluye lo que hay por revisar, cómo se corrige cada punto y el detalle de los servicios.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/capturas/informe-oscuro.png">
  <img src="assets/capturas/informe-claro.png" alt="Páginas del informe de dwebs y sus tres formatos" width="100%">
</picture>

Mira un informe completo, hecho con datos de muestra:

| Formato | Para qué | Ejemplo |
| :-- | :-- | :-- |
| **PDF** | Leer, imprimir o enviar | [dwebs-ejemplo.com.pdf](ejemplos/dwebs-ejemplo.com.pdf) |
| **Markdown** | Editar o pegar en tus notas | [dwebs-ejemplo.com.md](ejemplos/dwebs-ejemplo.com.md) |
| **JSON** | Usarlo en otras herramientas | [dwebs-ejemplo.com.json](ejemplos/dwebs-ejemplo.com.json) |

## Claro u oscuro, en español o inglés

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/capturas/temas-oscuro.png">
  <img src="assets/capturas/temas-claro.png" alt="dwebs en tema oscuro y claro, en español, en inglés y en el teléfono" width="100%">
</picture>

<br>

## Primeros pasos

1. **Entra en [dwebs.montoy4d.com](https://dwebs.montoy4d.com)** y escribe un dominio tuyo o que tengas permiso de revisar.
2. **Lee el titular** y abre los servicios marcados en naranja.
3. **Guarda los hallazgos** que te sirvan y descarga el informe.

No necesitas cuenta para empezar. Con una tienes más consultas al día y puedes conservar lo que guardes. Desde una VPN o Tor sí hace falta. La [guía](https://dwebs.montoy4d.com/#guia) explica cómo leer un resultado.

## Seguridad y privacidad

- No pide correo, teléfono ni nombre, tampoco para crear una cuenta.
- No guarda tu IP ni lleva un registro de quién consulta qué.
- Sin publicidad de terceros, analítica ni rastreadores.
- Sin cuenta, el resultado se borra a los 30 minutos. Si borras tu cuenta, se borra todo lo que había en ella.
- Contraseñas protegidas con Argon2id y segundo factor opcional.
- Las portadas se abren en un navegador aislado, sin acceso a la base de datos ni a las claves.

El detalle completo está en la [política de privacidad](https://dwebs.montoy4d.com/#privacidad). ¿Encontraste una vulnerabilidad? Repórtala de forma privada siguiendo [SECURITY.md](SECURITY.md).

## Si el dominio es tuyo

Puedes impedir que dwebs lo consulte con un registro DNS, sin escribir a nadie:

```text
_dwebs.tudominio.com   TXT   "no"
```

Qué recibe un sitio cuando dwebs lo visita: [dwebs.montoy4d.com/#visitas](https://dwebs.montoy4d.com/#visitas).

## Uso responsable

dwebs muestra lo que un dominio enseña en público. Un resultado **no es un permiso para atacarlo** ni reemplaza una prueba de penetración. Lee el [uso permitido](https://dwebs.montoy4d.com/#uso).

## Ideas y errores

¿Algo falla o te gustaría ver otro servicio? [Abre un issue](../../issues/new/choose) con el formulario de error o de idea. Para lo demás, escribe a [dwebs@montoy4d.com](mailto:dwebs@montoy4d.com).

## Derechos

© 2026 Adrián Montoya. Todos los derechos reservados. dwebs no es de código abierto: este repositorio contiene su presentación, no su código. El nombre, el logotipo, los textos y las imágenes se usan según [LICENSE](LICENSE).

---

<div align="center">
<sub>Creado por <b>Adrián Montoya</b> · <a href="https://montoy4d.com">montoy4d.com</a></sub>
</div>
