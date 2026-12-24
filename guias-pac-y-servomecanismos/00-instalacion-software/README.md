# 00 · Instalación y uso del software

[← Guías de PAC y servomecanismos](../README.md)

Estas guías te llevan desde un computador sin nada instalado hasta el gemelo digital de la formadora de cajas moviéndose con un programa que corre en un controlador emulado. Al terminarlas sabrás:

- saber qué licencia tiene cada programa y dónde obtenerlo legalmente;
- crear un controlador emulado, comunicarte con él y descargarle un programa;
- programar y probar un rung en Ladder;
- publicar los tags del controlador por OPC DA y conectarlos al gemelo en NX MCD.

Con eso tienes todo lo necesario para el [proyecto industrial](../../02-proyecto-industrial/README.md) (Parte 1, formadora de cajas). Lo que aprendes aquí, más las [guías 0 a 6](../README.md), es la base para conectar por tu cuenta el gemelo de la etiquetadora con el PAC físico en el [Proyecto Máquina Etiquetadora](../../03-proyecto-maquina-etiquetadora/README.md) (Parte 2).

## Software del entorno de simulación

El proyecto industrial usa estos programas. Cómo obtener cada uno de forma legal está en la [guía 01 · Software y licencias](01-software-y-licencias.md):

| Software | Versión | Función |
| --- | --- | --- |
| Studio 5000 Logix Designer | v32 | Programar el controlador en Ladder y ver tendencias (Trends) |
| Studio 5000 Logix Emulate | — | Emular un controlador Logix 5570 con ejes virtuales |
| RSLinx Classic | — | Drivers de comunicación y servidor OPC DA (*RSLinx OPC Server*) |
| OPC Test Client | — | Verificar que los tags del controlador se publican por OPC |
| OPC Core Components | x86 y x64 | Librerías OPC DA para Windows 10 |
| Siemens NX Mechatronics Concept Designer | NX 12, modelo v0.5 | Gemelo digital de la formadora de cajas |

## Requisitos del computador

Sirve un computador de escritorio o portátil con:

| Recurso | Mínimo |
| --- | --- |
| Memoria RAM | 8 GB (16 GB recomendado) |
| Disco libre | 100 GB (mejor en SSD) |
| Procesador | Intel Core i5 de 6.ª generación o superior |
| Sistema operativo | Windows 10 u 11 |

## Cómo encajan los programas

```mermaid
flowchart LR
    S5["Studio 5000<br/>Logix Designer<br/>(escribes el programa)"] -- "descarga" --> EM["Logix Emulate<br/>(ejecuta el programa)"]
    RS["RSLinx Classic<br/>driver Virtual Backplane<br/>+ servidor OPC DA"] --- EM
    S5 -. "se comunica a través de" .-> RS
    OPC["OPC Test Client<br/>(verificas los tags)"] -- "lee" --> RS
    NX["NX MCD<br/>gemelo digital"] -- "lee y escribe tags<br/>por OPC DA" --> RS
```

En el Proyecto Máquina Etiquetadora cambia una sola pieza: en vez de Logix Emulate, el programa corre en el PAC físico del laboratorio, y RSLinx llega a él por Ethernet. El resto de la cadena es la misma.

## Pasos

| # | Guía | Resultado |
| --- | --- | --- |
| 1 | [Software y licencias](01-software-y-licencias.md) | Sabes con qué licencia usas cada programa y lo obtuviste de su página oficial |
| 2 | [Studio 5000, Logix Emulate y RSLinx](02-studio5000-emulate-rslinx.md) | Un controlador emulado, el driver de comunicación, un primer programa probado y el programa base de la formadora en *Remote Run* |
| 3 | [OPC DA y gemelo en NX MCD](03-opc-da-y-nx-mcd.md) | Los tags se ven en OPC Test Client y el gemelo se mueve con el controlador |
| 4 | [Problemas frecuentes](04-problemas-frecuentes.md) | Consulta cuando algo no funcione |

### Prueba de humo

Antes de pasar al proyecto industrial, verifica:

- [ ] Tienes acceso, con licencia válida, a Studio 5000 v32, Logix Emulate, RSLinx Classic y NX MCD ([guía 01](01-software-y-licencias.md)).
- [ ] Hiciste la prueba de arranque y parada en un controlador emulado (guía 2, parte C).
- [ ] `BOX_FORMING_LADDER_RS32_logixEmulate.ACD` abre en Studio 5000 y está en *Remote Run* en el controlador emulado.
- [ ] OPC Test Client muestra `Eje_X_Posicion_Actual`, `Eje_Y_Posicion_Actual` y `Eje_Z_Posicion_Actual` con calidad *Good*.
- [ ] NX abre `000 - CASE ERECTOR CYBER PHYSICAL SYSTEM`, las señales están mapeadas y, con `START_ALL`, la banda se mueve y aparecen cajas.

## Fuentes

- *Recomendaciones Proyecto Industrial Servomecanismos v25-2S*, V. H. Grisales Palacio.
- *Guía de comunicación Logix Emulate con Studio 5000* (v32), LAB AUTO · Laboratorio de Automatización.
- *Guía de Box Forming Motion Control Project* (actualización junio de 2023), H. Forero Correa y V. H. Grisales Palacio, secciones 4, 5 y 6.4.
