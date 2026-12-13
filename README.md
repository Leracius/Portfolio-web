# Axel Quintana · Portfolio

**Desarrollador fullstack · Córdoba, Argentina**

Mi espacio para presentar lo que construyo: aplicaciones web, las tecnologías que utilizo y las decisiones detrás de cada proyecto. Este portfolio reúne una presentación personal, una selección de trabajos y formas de contactarme.

[GitHub](https://github.com/Leracius) · [LinkedIn](https://www.linkedin.com/in/axel-quintana/) · [Correo](mailto:lucasaxelqg15@gmail.com)

## Qué vas a encontrar

- **Presentación:** mi perfil y enfoque como desarrollador.
- **Proyectos:** casos breves con problema, implementación y decisiones, capturas con perspectiva al hacer scroll, tecnologías desplegables y enlaces a la aplicación y al código.
- **Sobre mí:** herramientas con las que trabajo en frontend y backend.
- **Contacto:** acceso directo a correo, LinkedIn y WhatsApp.

La interfaz tiene un diseño adaptable a escritorio y móvil, navegación por secciones, menú móvil, foco visible para teclado y soporte para la preferencia de movimiento reducido. Las secciones se revelan al hacer scroll con Motion, con entradas suaves que se reproducen una sola vez.

## Proyectos destacados

### Mi Kiosco

Aplicación de consulta de precios y administración de productos con búsqueda, filtros y escaneo de códigos EAN-13, EAN-8 y UPC-A. El catálogo se almacena en PostgreSQL mediante Supabase; la administración requiere Supabase Auth y permisos controlados por RLS.

![Catálogo de Mi Kiosco](public/mi-kiosco.png)

**Tecnologías:** React · TypeScript · Vite · CSS · Supabase · PostgreSQL · Supabase Auth · RLS · ZXing · PWA · Service Worker · Web App Manifest · Inter (Fontsource) · Node.js Test Runner · Oxlint · Vercel.

[Probar Mi Kiosco](https://mi-kiosco-nine.vercel.app/) · [Ver repositorio](https://github.com/Leracius/mi-kiosco) · [Ver diseño en Figma](https://www.figma.com/design/iwsSx3XchUbCuJBBrCzjOZ/mi-kiosco)

### Muro Libre

Muro de publicaciones con alias y reacciones. La demo guarda datos en el navegador. El repo documenta su auditoría de seguridad e incluye una suite de Playwright.

![Formulario y publicaciones de Muro Libre](public/muro-libre.png)

[Probar Muro Libre](https://fake-tw-app.vercel.app/) · [Ver repositorio](https://github.com/Leracius/muro-libre)

### Electro

Demo de tienda de tecnología con búsqueda, favoritos, carrito y un asistente de compras integrado con Gemini.

![Tienda de tecnología Electro](public/electro.jpg)

[Probar Electro](https://electro.astroform.online/) · [Ver repositorio](https://github.com/Leracius/electro-store-demo)

### GLB Viewer Pro

Visor e inspector 3D para modelos GLB y glTF. Incluye carga local por arrastrar y soltar, modelos de muestra, cámara orbital, controles de animación, wireframe, presets de iluminación e información técnica de la geometría. Los archivos locales se procesan en memoria, sin subirlos a un servidor.

![GLB Viewer Pro con un modelo 3D](public/glb-viewer-pro.png)

**Tecnologías:** Three.js · React Three Fiber · React · TypeScript · Drei · Tailwind CSS · Vite · WebGL · React Router · Lucide React · React Compiler · Babel · ESLint · Vercel.

[Probar GLB Viewer Pro](https://glb-viewer-wheat.vercel.app/) · [Ver repositorio](https://github.com/Leracius/GLB-viewer)

## Otros proyectos

### My Workout App

Aplicación web para registrar entrenamientos de fuerza, crear rutinas y consultar sesiones desde un calendario. Incluye registro de series, pesos y repeticiones, temporizador de descanso y bibliotecas de ejercicios. Los datos de entrenamiento se guardan localmente en el navegador.

![Pantalla de inicio de My Workout App](public/my-workout-app.png)

**Tecnologías del proyecto:** Next.js · React · TypeScript · Tailwind CSS · PWA

[Probar My Workout App](https://mygymapp-chi.vercel.app/) · [Ver repositorio](https://github.com/Leracius/GYM-APP)

### Marvel Comics Explorer

Explorador de cómics con búsqueda por título, filtros por héroe y serie, paginación y fichas con portada, descripción y creadores. Las consultas a Marvel Metadata API se realizan con Axios y sus respuestas se validan con Zod; Zustand centraliza los resultados y los estados de carga y error.

![Vista móvil de Marvel Comics Explorer](public/marvel-comics.jpg)

**Tecnologías:** React · TypeScript · Tailwind CSS · Zustand · Zod · Axios · React Router · Vite · PostCSS · Autoprefixer · ESLint · Netlify.

[Probar Marvel Comics Explorer](https://astounding-faloodeh-adf338.netlify.app/) · [Ver repositorio](https://github.com/Leracius/marvel-comics)

## Tecnologías del portfolio

Este repositorio utiliza **React**, **Vite**, **Motion** y **CSS**, con componentes escritos en JavaScript. El contenido de los proyectos está separado en un archivo JSON para facilitar su actualización.

Es un sitio estático: no requiere una base de datos ni variables de entorno. El contacto por correo abre el cliente de correo del visitante.

## Ejecutar localmente

Necesitás Node.js 26.x con npm y Git. La versión está declarada en `package.json` y `.nvmrc` para mantener el entorno local y Vercel alineados.

```bash
git clone https://github.com/Leracius/Portfolio-web.git
cd Portfolio-web
npm ci
npm run dev
```

Abrí la dirección local que indique Vite en la terminal.

| Comando           | Función                                                  |
| ----------------- | -------------------------------------------------------- |
| `npm run dev`     | Inicia el servidor de desarrollo.                        |
| `npm start`       | Alternativa al servidor de desarrollo.                   |
| `npm run build`   | Genera la versión de producción en `dist/`.              |
| `npm run preview` | Permite revisar localmente la compilación de producción. |

Para revisar la versión de producción:

```bash
npm run build
npm run preview
```

## Estructura principal

```text
Portfolio-web/
├── public/
│   ├── favicon.svg          # Identidad del portfolio
│   └── my-workout-app.png   # Captura del proyecto destacado
├── src/
│   ├── App.jsx              # Secciones, navegación y tarjetas de proyectos
│   ├── main.jsx             # Punto de entrada de React
│   └── styles/
│       ├── index.css        # Variables visuales y estilos globales
│       └── App.css          # Composición y diseño adaptable
├── projects.json            # Contenido del catálogo de proyectos
├── index.html               # Idioma, título y metadatos
└── vite.config.js           # Configuración de Vite
```

## Actualizar el contenido

- **Agregar o editar proyectos:** modificá `projects.json`. Cada entrada incluye `id`, `name`, `category`, `link`, `img`, `tools`, `desc` y `details`. En `link`, la primera URL corresponde al repositorio y la segunda a la aplicación. Usá un `id` único.
- **Cambiar capturas:** guardalas en `public/` y referencialas desde el JSON, por ejemplo, `/mi-proyecto.png`. Si una imagen no carga, la tarjeta muestra el nombre del proyecto.
- **Editar la presentación y los contactos:** modificá `src/App.jsx`.
- **Ajustar colores, tipografía y distribución:** editá los archivos de `src/styles/`.
- **Actualizar la información para buscadores y redes:** modificá los metadatos de `index.html`.

Las fuentes se cargan desde Google Fonts, con fuentes de respaldo del sistema.

## Publicación

La carpeta `dist/`, generada con `npm run build`, puede alojarse en un servicio de hosting estático. La configuración habitual es:

- **Comando de compilación:** `npm run build`
- **Directorio de salida:** `dist`

## Interacciones y créditos

La identidad visual utiliza azul marino, azul y cian. La portada incluye un fondo de gradientes suaves que responde al cursor; se puede pausar y se detiene fuera de pantalla o cuando la pestaña no está visible. Las capturas tienen perspectiva vinculada al scroll y un brillo tenue con el cursor. Los botones principales usan una transición interactiva y contacto tiene un revelado progresivo. Los efectos respetan la preferencia de movimiento reducido.

Mi Kiosco incluye un comparador desplegable entre el archivo de Figma y la implementación. El visor externo se carga solo al abrirlo y conserva los permisos de lectura del archivo en Figma.

Las adaptaciones de Container Scroll Animation (Aceternity UI) e Interactive Hover Button (Magic UI) se documentan en [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). No se agregaron dependencias adicionales para estos efectos.

## Contacto

¿Tenés un proyecto en mente o una oportunidad para conversar?

- [LinkedIn · Axel Quintana](https://www.linkedin.com/in/axel-quintana/)
- [Correo · lucasaxelqg15@gmail.com](mailto:lucasaxelqg15@gmail.com)
- [GitHub · Leracius](https://github.com/Leracius)
