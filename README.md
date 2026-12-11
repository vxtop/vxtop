<p align="center"><img src="docs/assets/logo.svg" alt="vxtop" width="236"></p>

<p align="center"><b>Español</b> · <a href="README.en.md">English</a></p>

<a href="https://vxtop.github.io">
  <img src="docs/hero.webp" width="100%" alt="vxtop: carpetas y programas como cubos 3D, con la actividad del equipo en vivo">
</a>

<h1 align="center">vxtop</h1>

<p align="center"><b>Un observatorio 3D de tu equipo, de solo lectura.</b></p>

<p align="center">
  <a href="https://vxtop.github.io"><img src="https://img.shields.io/badge/web-vxtop.github.io-0ea5a4?style=flat-square" alt="Web"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/licencia-Apache%202.0-blue?style=flat-square" alt="Licencia Apache 2.0"></a>
  <img src="https://img.shields.io/badge/Node.js-18.15%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js 18.15+">
  <img src="https://img.shields.io/badge/three.js-incluido-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="three.js">
  <a href="https://github.com/vxtop/vxtop/releases/latest"><img src="https://img.shields.io/github/v/release/vxtop/vxtop?style=flat-square&label=versi%C3%B3n" alt="Última versión"></a>
</p>

<p align="center"><a href="docs/guia.md">Guía completa</a> · <a href="docs/arquitectura.md">Arquitectura</a> · <a href="CHANGELOG.md">Cambios</a> · <a href="ROADMAP.md">Hoja de ruta</a></p>

## Qué es

Cada carpeta es un cubo de 27 celdas, cada programa abierto otro cubo, y lo que se está usando *ahora mismo* se enciende y se mueve: lo que haces tú, lo que hacen otros programas o lo que hace un agente de IA como Claude Code.

Un explorador de archivos enseña *dónde* están las cosas. vxtop enseña *qué está pasando*: qué carpetas se escriben, qué programa las toca, qué lee o edita un agente de IA, y cuánto pesa y qué antigüedad tiene todo, de un vistazo, en un espacio que se gira, se acerca y se pulsa.

Solo **observa**. Nunca crea, cambia ni borra nada de lo que mira y nunca actúa sobre procesos ni sobre el sistema.

> **¿Buscas hablar con Claude en el espacio 3D?** Eso es [Prisma](https://github.com/vxtop/prisma), un proyecto aparte que nace de vxtop ([web](https://vxtop.github.io/prisma/)). vxtop solo observa.

## Características

- **Carpetas como cubos de datos**: 27 celdas, tipo de archivo × profundidad × antigüedad.
- **En vivo**: solo lo que se usa ahora. Una carpeta aparece cuando algo la toca y se apaga a los 8 s sin actividad. Cada punto que viaja es un archivo tocado de verdad, en ámbar si es Claude, turquesa si eres tú y gris azulado si es otro programa.
- **Programas como cubos**: el tamaño es la memoria, las celdas encendidas la CPU, con su icono real. El que tienes delante lleva un halo ámbar.
- **Vista previa al pasar el cursor**: las ventanas de los programas que usan esa carpeta y las imágenes, vídeos y textos que se están tocando.
- **Sigue a la IA**: qué leen, buscan y escriben las sesiones de Claude Code, archivo a archivo.
- **Cinco vistas**: Espacio, Sistema (procesos y red), Tareas (un administrador de tareas en 3D), Árbol (como `tree`, cada carpeta un cubo) y un visor de archivos (código, imágenes, vídeo, audio, PDF y modelos 3D).
- **Índices de unidades enteras**: millones de archivos, al día en segundo plano.
- **Servidor MCP** para que una IA abra y observe carpetas.
- **Sin dependencias y sin conexión**: Node.js y three.js incluido. Nada sale de tu equipo.

## Vista

![vxtop: carpetas y programas como cubos, en vivo](docs/assets/demo.gif)

| Carpeta seleccionada | Vista Árbol |
|---|---|
| ![Carpeta seleccionada](docs/assets/selected.png) | ![Vista Árbol](docs/assets/tree.png) |

## Empezar

Necesitas [Node.js](https://nodejs.org) 18.15 o superior y Chrome o Edge. Windows es la plataforma más completa; Linux funciona; macOS no está probado.

```bash
npx github:vxtop/vxtop                 # vista en vivo de todo el equipo
npx github:vxtop/vxtop C:\codigo\proyecto --expand
```

O clónalo:

```bash
git clone https://github.com/vxtop/vxtop.git
cd vxtop
node server.js            # abre http://127.0.0.1:4827/
```

En Windows, doble clic en **`vxtop.vbs`**: ventana propia, sin consola, y al cerrarla se cierra todo.

| Opción | |
|---|---|
| `[carpeta ...]` | abre esas carpetas como cubos (por defecto: vista en vivo) |
| `--expand` | abre también sus subcarpetas |
| `--port 4827` | puerto en el que escucha (solo 127.0.0.1) |
| `--no-open` | no abre el navegador |
| `--no-live` | sin vista en vivo (no vigila las unidades) |

**Controles:** un clic selecciona, centra y abre · el cursor encima muestra lo que se usa ahí · arrastrar gira, clic derecho y arrastrar desplaza, la rueda acerca · `H` encuadrar · `V` Sistema · `T` Tareas · `A` Árbol · `?` ayuda.

¿Quieres probarlo sin enseñar tus archivos? `npm run demo` abre un estudio ficticio (proyectos, fotos, documentos).

Todo lo demás está en la [guía](docs/guia.md).

### Para agentes de IA (MCP)

```bash
claude mcp add vxtop -- node /ruta/a/vxtop/mcp.js
```

Entre sus herramientas están `vxtop_open`, `vxtop_observe`, `vxtop_cube`, `vxtop_file`, `vxtop_system` y `vxtop_focus`. La lista completa está en la [guía](docs/guia.md#para-una-ia-mcp).

## Cómo funciona

Es una aplicación web local: un servidor Node.js (`server.js`) que **lee** el equipo y un cliente three.js que lo dibuja, sin dependencias de npm y sin paso de compilación. Los índices de unidades se construyen en un hilo aparte (`indexer.js`), en Windows un ayudante de PowerShell (`pshost.ps1`) aporta ventanas, iconos y archivos abiertos, y el servidor MCP (`mcp.js`) habla con el servidor por HTTP con token.

El cliente es un único módulo ES repartido en ficheros ordenados (`public/js/NN-*.js`); el servidor los concatena con un *source map*. Los detalles, en la [arquitectura](docs/arquitectura.md).

### Privacidad y seguridad

- Solo escucha en `127.0.0.1`, cada consulta lleva un token de sesión y se rechazan las peticiones de otros orígenes.
- Solo lectura: la única carpeta en la que escribe es la suya (`~/.vxtop`).
- Las imágenes en vivo de tus ventanas están **desactivadas** hasta que las permites y nunca salen del equipo.
- Arranca sin administrador. Un clic en la insignia «SOLO LECTURA» lo reinicia con administrador (Windows pide confirmación) para ver la caché DNS y los archivos abiertos por proceso.
- Efectos del propio sistema operativo: leer un archivo actualiza su fecha de último acceso, y OneDrive descarga los archivos que solo estaban en la nube si se leen.

Más en [SECURITY.md](SECURITY.md).

### Desarrollo

```bash
npm test             # prueba rápida, sin navegador
npm run test:e2e     # prueba de interacción en Chrome sin interfaz
npm run check        # comprobación de sintaxis
npm run demo         # un estudio ficticio para probar o enseñar vxtop sin tus archivos
```

Cómo contribuir, en [CONTRIBUTING.md](CONTRIBUTING.md).

## Licencia

[Apache 2.0](LICENSE) © 2026 virtuanista. Puedes usar, modificar y compartir vxtop, también con fines comerciales, siempre que conserves el aviso de autoría y el archivo [NOTICE](NOTICE) (es decir, que des crédito al autor) e indiques qué has cambiado.

---

<p align="center">Hecho por <a href="https://github.com/virtuanista">Pepe Alvar</a> · <a href="https://virtuanista.github.io/">Portafolio</a> · <a href="https://virtuanista.github.io/p/vxtop/">Ficha del proyecto</a></p>
