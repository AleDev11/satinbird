<p align="center">
  <img src="docs/banner.png" alt="Satinbird" width="100%">
</p>

# Satinbird

Design screens as real HTML and CSS, by hand or with an AI agent next to you
through MCP, and take the code with you.

**[Download the latest version](https://github.com/AleDev11/satinbird/releases/latest)**
or choose your system at [satinbird.dev](https://satinbird.dev):

- **Windows 10 and 11**: `-setup.exe` installs it for your user, without admin
  rights; `-portable-x64.zip` runs from any folder.
- **macOS 13 or later**, Apple silicon and Intel: `-macos.dmg`. The first time,
  macOS says it cannot check the app: open System Settings, **Privacy &
  Security**, and choose **Open Anyway**.
- **Linux**, 64-bit: `-linux-x64.AppImage` (allow it to run with `chmod +x`),
  `.deb` or `.rpm`.

When a new version is out, Satinbird tells you. On Windows it installs it when
you say so; elsewhere it opens the download.

<p align="center">
  <img src="docs/canvas.png" alt="The Satinbird canvas with a landing page, its layers and the inspector" width="100%">
</p>

## What it does

- **A canvas like Figma**: frames, layers, auto layout, components with
  variants and one page shown at several widths at once. Every mockup is a
  real web page, and **Preview** runs it as one.
- **A design system that drives everything**: variables with light and dark
  modes, class styles and a starter kit in the style of shadcn/ui. Share one
  design system between a client's projects, and each project updates when it
  changes.
- **AI agents on the canvas**: Claude Code, Codex, Cursor or any MCP client
  can read your project and design with your components. Each agent has its
  own cursor, and everything it does can be undone. Set it up once for every
  project.
- **Diagrams and data models**: flow diagrams with Mermaid in and out, and
  database models from a SQL dump of PostgreSQL, SQLite or MySQL, out as
  PostgreSQL. Agents draw them too.
- **Your own React app on the canvas**: link an app made with React and Vite, see
  its real pages run as live frames, and edit them there. Changes are written
  into its source.
- **History and versions**: a timeline of every step, yours and the agents',
  and versions kept in the project, named or every 10 minutes of work.
- **Code you can ship**: export to React or Astro with Tailwind CSS v4 and
  the structure of shadcn/ui.

<p align="center">
  <img src="docs/agents.png" alt="Claude Code and Codex designing a booking page, each with its own cursor" width="100%">
</p>

<p align="center">
  <img src="docs/history.png" alt="The History panel with steps by you and by two agents" width="100%">
</p>

<p align="center">
  <img src="docs/diagram.png" alt="A booking flow diagram with a decision selected" width="100%">
</p>

How to use it: [docs](https://satinbird.dev/docs/), and a
[guide for AI agents](https://satinbird.dev/docs/ai/).

Found a problem or have an idea? [Open an issue](https://github.com/AleDev11/satinbird/issues).

Satinbird is free to download and use under its [terms of use](LICENSE.md).
The designs you make and the code it exports are yours.

---

**Español.** Diseña pantallas como HTML y CSS reales, a mano o con un agente de
IA a tu lado por MCP, y llévate el código: un lienzo como Figma, un design
system que lo mueve todo y se comparte entre los proyectos de un cliente,
agentes con su propio cursor, diagramas y modelos de datos, un historial de
cada paso con versiones, y exportación a React o Astro con Tailwind.
**[Descarga la última versión](https://github.com/AleDev11/satinbird/releases/latest)**:
para Windows, el instalador (`-setup.exe`, sin permisos de administrador) o el
zip portable; para Mac, la imagen de disco (`-macos.dmg`; la primera vez hay que
elegir **Abrir igualmente** en Ajustes del Sistema, Privacidad y seguridad); para
Linux, el AppImage o los paquetes `.deb` y `.rpm`. Cómo se usa:
[documentación](https://satinbird.dev/es/docs/). ¿Un fallo o una idea?
[Abre una issue](https://github.com/AleDev11/satinbird/issues).
Se descarga y se usa gratis según sus [condiciones de uso](LICENSE.md) (en
inglés); tus diseños y el código que exporta son tuyos.
