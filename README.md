<h1 align="center">Práctica: portfolio con Astro</h1>

<p align="center">Proyecto de práctica para aprender Astro, TypeScript y Tailwind CSS. No es mi web actual.</p>

<p align="center">
  <img alt="Astro" src="https://img.shields.io/badge/Astro-BC52EE?style=for-the-badge&logo=astro&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white">
  <img alt="Netlify" src="https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white">
</p>

<p align="center"><a href="https://fedorlit.netlify.app"><b>Ver la práctica</b></a> · <a href="https://fedorlitvinov.com"><b>Ir a mi web actual</b></a></p>

<img src="https://github.com/user-attachments/assets/d7b5c13b-c6a2-4df6-8ca0-bfaf8e0382ad" alt="Página de inicio del portfolio">

## Características

- Diseño adaptable a móvil, tableta y escritorio.
- Tema claro, oscuro o del sistema.
- Proyectos y experiencia en archivos JSON, fáciles de actualizar.

## Estructura

```
src/pages/       página principal
src/components/  secciones, iconos y elementos reutilizables
src/data/        projects.json y experience.json
src/layouts/     plantilla base
public/          imágenes
```

## Desarrollo

```bash
git clone https://github.com/fedorlit/porfolio.git
cd porfolio
pnpm install
pnpm dev
```

| Comando | Acción |
| --- | --- |
| `pnpm dev` | Servidor local en `localhost:4321` |
| `pnpm build` | Comprueba los tipos y genera la web en `dist/` |
| `pnpm preview` | Previsualiza la versión generada |

## Autor

**Fedor Litvinov** · [GitHub](https://github.com/fedorlit) · [Portfolio](https://fedorlitvinov.com)
