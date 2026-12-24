# 01 · Software y licencias

[← Instalación](README.md) · Siguiente: [Studio 5000, Logix Emulate y RSLinx →](02-studio5000-emulate-rslinx.md)

**Resultado:** sabes qué programas usa el curso, qué licencia tiene cada uno y dónde obtenerlo en la página oficial de su fabricante.

> [!IMPORTANT]
> **Reglas de uso del software**
>
> - LAB AUTO no distribuye instaladores, máquinas virtuales con software preinstalado, archivos de licencia ni claves de activación.
> - Descarga cada programa **solo** desde la página oficial indicada aquí. No uses copias de terceros ni herramientas que evadan una licencia.
> - Las versiones gratuitas, educativas y de prueba tienen condiciones (duración, uso no comercial, datos de registro). Léelas al registrarte y respétalas.
> - La universidad dispone de licencias institucionales para parte de este software, por ejemplo Studio 5000 en los equipos del laboratorio y NX desde un servidor de licencias de la universidad. Pregunta en el laboratorio cómo acceder a ellas.

## Resumen

| Programa | Para qué se usa | Fabricante | Acceso legal | Página oficial |
| --- | --- | --- | --- | --- |
| Studio 5000 Logix Designer | Programar el controlador; el proyecto industrial usa la v32 | Rockwell Automation | Licencia comercial o institucional | [PCDC](https://compatibility.rockwellautomation.com/Pages/home.aspx) |
| Studio 5000 Logix Emulate | Emular el controlador del proyecto industrial | Rockwell Automation | Licencia comercial o institucional | [PCDC](https://compatibility.rockwellautomation.com/Pages/home.aspx) |
| RSLinx Classic | Comunicaciones y servidor OPC DA | Rockwell Automation | Versión *Lite* gratuita, **sin OPC**; versión completa con activación | [PCDC](https://compatibility.rockwellautomation.com/Pages/home.aspx) |
| FactoryTalk Logix Echo | Emulación de controladores (alternativa para practicar) | Rockwell Automation | Prueba gratuita de 30 días | [Anuncio de la prueba](https://www.rockwellautomation.com/es-co/company/news/blogs/factorytalk-logix-echo-30.html) |
| FactoryTalk Design Studio | Programación Logix en la nube (alternativa para practicar) | Rockwell Automation | Prueba gratuita de 90 días | [Prueba gratuita](https://www.rockwellautomation.com/en-us/products/software/factorytalk/design-studio/free-trial.html) |
| NX Mechatronics Concept Designer | Gemelo digital de la formadora | Siemens | Licencia académica de la universidad | [Pruebas de NX](https://www.siemens.com/en-us/products/cad-cam-software/trials/) |
| Factory I/O | Escenas 3D para control discreto (Comunicaciones Industriales y SCADA) | Real Games | Prueba gratuita de 30 días; ediciones de pago | [Prueba gratuita](https://factoryio.com/start-trial) |
| RobotStudio | Simulación y programación de robots ABB (Comunicaciones Industriales y SCADA) | ABB | Modo básico sin licencia; prueba de 30 días; licencias educativas | [RobotStudio](https://new.abb.com/products/robotics/es/software-y-digital/robotstudio/robotstudio) |
| Node-RED | Tablero SCADA, Modbus y MQTT (Comunicaciones Industriales y SCADA) | OpenJS Foundation | Software libre (licencia Apache 2.0) | [nodered.org](https://nodered.org/) |
| Python | Herramienta `perfil_trapezoidal.py` del proyecto industrial | Python Software Foundation | Software libre (licencia PSF) | [python.org](https://www.python.org/downloads/) |
| TIA Portal | Referencia para comparar con el entorno Siemens | Siemens | Prueba gratuita de 21 días | [TIA Portal](https://www.siemens.com/en-us/products/tia-portal/) |

Las capturas de esta guía muestran las páginas oficiales tal como se veían el **24 de diciembre de 2026**. Los fabricantes cambian sus páginas y sus condiciones; si algo no coincide, la página oficial manda. Todas las marcas pertenecen a sus titulares.

## 1. Rockwell Automation: Studio 5000, Logix Emulate y RSLinx

Rockwell publica sus descargas en el **Product Compatibility and Download Center (PCDC)**. Descargar e instalar Studio 5000 Logix Designer o Logix Emulate requiere validar una licencia (*Download by serial number*). En las páginas oficiales de Rockwell no hay una versión de prueba pública de Studio 5000 Logix Designer.

<p align="center"><img src="img/paginas-oficiales/rockwell-pcdc-descargas.jpg" alt="Página de inicio del Product Compatibility and Download Center de Rockwell Automation, con las opciones Find downloads y Download by serial number" width="640"></p>
<p align="center"><sub><b>Figura 1.</b> Product Compatibility and Download Center (PCDC). Captura de compatibility.rockwellautomation.com, 24-dic-2026.</sub></p>

**Cómo trabajar el proyecto industrial con licencia:** el programa base es un proyecto v32 que corre en Logix Emulate. Úsalo en los equipos del laboratorio o con la licencia institucional que te indique el laboratorio.

**RSLinx Classic Lite** se descarga gratis del PCDC con una cuenta de Rockwell. Según la documentación de Rockwell, esa versión **no soporta OPC**. El gemelo de NX y Factory I/O se conectan por OPC DA, así que para ellos se necesita RSLinx Classic activado.

### Alternativas de prueba para practicar

- **FactoryTalk Logix Echo**: Rockwell ofrece una licencia de prueba de 30 días de su software de emulación de controladores. Emula las familias recientes de controladores y requiere una versión compatible de Studio 5000 Logix Designer; no reemplaza el entorno v32 del proyecto industrial.

<p align="center"><img src="img/paginas-oficiales/rockwell-logix-echo-prueba-30-dias.jpg" alt="Página de Rockwell Automation que anuncia 30 días de acceso gratuito a FactoryTalk Logix Echo" width="640"></p>
<p align="center"><sub><b>Figura 2.</b> Prueba de 30 días de FactoryTalk Logix Echo. Captura de rockwellautomation.com, 24-dic-2026.</sub></p>

- **FactoryTalk Design Studio**: programación de controladores Logix desde el navegador, con prueba gratuita de 90 días. El formulario de registro pide correo, empresa o institución y datos de contacto.

<p align="center"><img src="img/paginas-oficiales/rockwell-factorytalk-design-studio-prueba.jpg" alt="Página de la prueba gratuita de 90 días de FactoryTalk Design Studio" width="640"></p>
<p align="center"><sub><b>Figura 3.</b> Prueba de 90 días de FactoryTalk Design Studio. Captura de rockwellautomation.com, 24-dic-2026.</sub></p>

## 2. Siemens NX y Mechatronics Concept Designer

El gemelo de la formadora está hecho en **NX Mechatronics Concept Designer (MCD)**. NX MCD se usa con la **licencia académica de la universidad**, en los equipos y las condiciones que indique el laboratorio.

Siemens ofrece además:

- **NX Student Edition**: gratuita por un año, con herramientas de diseño 3D y de programación CAM. MCD no aparece entre las funciones que Siemens anuncia para esta edición, así que no sirve para abrir el gemelo; sí sirve para practicar modelado en NX.
- **Pruebas de NX de 30 días**: versiones de prueba de NX CAD y CAM que se ejecutan desde el navegador.

<p align="center"><img src="img/paginas-oficiales/siemens-nx-student-edition.jpg" alt="Página de Siemens con la sección de la edición para estudiantes, gratuita por un año, con diseño 3D y CAM" width="640"></p>
<p align="center"><sub><b>Figura 4.</b> Edición para estudiantes en la página de pruebas de NX. Captura de siemens.com, 24-dic-2026.</sub></p>

## 3. Factory I/O

**Factory I/O**, de Real Games, se descarga desde su página oficial con una prueba gratuita de 30 días de la *Ultimate Edition*, sin tarjeta de crédito. La prueba empieza la primera vez que se ejecuta el programa y requiere conexión a internet. Funciona en Windows. Al instalarlo, deja marcada la opción *OPC Dependencies* si vas a usar el driver OPC DA.

<p align="center"><img src="img/paginas-oficiales/factory-io-prueba-30-dias.jpg" alt="Página de Factory I/O para descargar la prueba gratuita de 30 días" width="640"></p>
<p align="center"><sub><b>Figura 5.</b> Prueba gratuita de 30 días de Factory I/O. Captura de factoryio.com, 24-dic-2026.</sub></p>

## 4. ABB RobotStudio

**RobotStudio** se descarga desde la página de ABB. Al instalarlo, funciona 30 días en modo *Premium* con todas las funciones; después pasa a modo básico, que solo permite las funciones en línea y el controlador virtual básico. ABB también tiene licencias para instituciones educativas.

<p align="center"><img src="img/paginas-oficiales/abb-robotstudio-prueba-30-dias.jpg" alt="Página de RobotStudio de ABB con el botón para descargar la prueba gratuita de 30 días y el de solicitar licencia" width="640"></p>
<p align="center"><sub><b>Figura 6.</b> Descarga de la prueba de 30 días de RobotStudio. Captura de abb.com, 24-dic-2026.</sub></p>

## 5. Node-RED

**Node-RED** es software libre bajo licencia Apache 2.0, mantenido por la OpenJS Foundation. Requiere Node.js y se instala con `npm install -g node-red`, como indica su página oficial.

<p align="center"><img src="img/paginas-oficiales/node-red-inicio.jpg" alt="Página de inicio de Node-RED con el comando de instalación npm install -g node-red" width="640"></p>
<p align="center"><sub><b>Figura 7.</b> Página oficial de Node-RED. Captura de nodered.org, 24-dic-2026.</sub></p>

## 6. Siemens TIA Portal

El curso no usa **TIA Portal**, pero las guías lo citan como referencia del entorno Siemens. Siemens ofrece una prueba gratuita de 21 días, que se descarga con una cuenta registrada en su portal de soporte.

<p align="center"><img src="img/paginas-oficiales/siemens-tia-portal-prueba-21-dias.jpg" alt="Página de TIA Portal de Siemens con el aviso de la prueba gratuita de 21 días" width="640"></p>
<p align="center"><sub><b>Figura 8.</b> Prueba de 21 días de TIA Portal. Captura de siemens.com, 24-dic-2026.</sub></p>

## Si necesitas una máquina virtual propia

Puedes crear tu propia máquina virtual, por ejemplo para usar Windows en un Mac. **VMware Workstation Pro** es gratuito para uso personal, educativo y comercial desde la versión 17.5.2, según el anuncio de Broadcom de noviembre de 2024; se descarga desde el portal de soporte de Broadcom con una cuenta registrada. El sistema operativo que instales dentro de la máquina virtual necesita su propia licencia, y cada programa del curso se instala con la licencia que le corresponda.

## Verificación

- [ ] Sabes con qué licencia vas a usar Studio 5000, Logix Emulate, RSLinx Classic y NX MCD: equipos del laboratorio o licencia institucional.
- [ ] Cada programa que instalaste en tu computador salió de la página oficial de su fabricante.
- [ ] Conoces la fecha en que vence cada versión de prueba que activaste.

## Fuentes oficiales

- Rockwell Automation. [Product Compatibility and Download Center](https://compatibility.rockwellautomation.com/Pages/home.aspx).
- Rockwell Automation. [RSLinx Classic Lite](https://www.rockwellautomation.com/en-in/docs/rslinx-classic/4-60/rslinx-classic-help-ditamap/overview/rslinx-classic-versions/rslinx-classic-lite-.html), ayuda de RSLinx Classic 4.60.
- Rockwell Automation. [Emule, pruebe y perfeccione: pruebe FactoryTalk Logix Echo](https://www.rockwellautomation.com/es-co/company/news/blogs/factorytalk-logix-echo-30.html).
- Rockwell Automation. [FactoryTalk Design Studio: Free 90-day Software Trial](https://www.rockwellautomation.com/en-us/products/software/factorytalk/design-studio/free-trial.html).
- Siemens. [NX CAD/CAM software trials](https://www.siemens.com/en-us/products/cad-cam-software/trials/).
- Siemens. [TIA Portal](https://www.siemens.com/en-us/products/tia-portal/).
- Real Games. [Try Factory I/O free for 30 days](https://factoryio.com/start-trial) e [Installing](https://docs.factoryio.com/installing/).
- ABB. [RobotStudio](https://new.abb.com/products/robotics/es/software-y-digital/robotstudio/robotstudio) y [FAQ de instalación y activación](https://tech-community.robotics.abb.com/t/faq-installation-activation/4264).
- OpenJS Foundation. [Node-RED](https://nodered.org/).
- Python Software Foundation. [Descargas de Python](https://www.python.org/downloads/).
- Broadcom. [Download and license VMware Desktop Hypervisor (Fusion Pro and Workstation Pro)](https://knowledge.broadcom.com/external/article/368667/download-and-license-vmware-desktop-hyp.html).

**Siguiente:** [Studio 5000, Logix Emulate y RSLinx →](02-studio5000-emulate-rslinx.md)
