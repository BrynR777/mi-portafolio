# Backlog de mi-portafolio

Este archivo es el **plan** del proyecto. Cada historia de usuario (HU) de aquí
se convierte en un **issue** en GitHub, se pone en el **tablero** de GitHub
Projects y se cierra con un **commit** que diga `closes #número`.

Formato de cada criterio de aceptación:

> `- [ ] Dado <contexto>, cuando <acción>, entonces <resultado esperado>.`

Cuando crees el issue en GitHub, escribe su número en la línea **Issue:**
(por ejemplo `**Issue:** #4`).

---

## HU-01 · Menú de navegación fijo  ✅ (ejemplo resuelto)

**Historia:** Como visitante del portafolio, quiero un menú fijo en la parte superior, para ir a cualquier sección sin hacer scroll.

**Etiquetas:** historia, frontend, prioridad-alta · **Estimación:** S

**Criterios de aceptación:**

- [ ] Dado que abro el portafolio, cuando miro la parte superior, entonces veo un menú con enlaces a "Sobre mí", "Proyectos" y "Contacto".
- [ ] Dado que estoy en la parte de arriba, cuando hago clic en "Proyectos", entonces la página baja hasta la sección de proyectos.
- [ ] Dado que hice scroll hasta el final, cuando miro la parte superior de la pantalla, entonces el menú sigue visible.

**Issue:** #1

---

## HU-02 · Sección de habilidades  ✅ (ejemplo resuelto)

**Historia:** Como reclutador, quiero ver las habilidades técnicas del aprendiz en una lista, para evaluar rápidamente si su perfil encaja con la vacante.

**Etiquetas:** historia, frontend · **Estimación:** S

**Criterios de aceptación:**

- [ ] Dado que abro el portafolio, cuando llego a la sección "Habilidades", entonces veo al menos 6 habilidades técnicas.
- [ ] Dado que estoy en la sección "Habilidades", cuando la leo, entonces las habilidades están agrupadas en "Frontend" y "Herramientas".
- [ ] Dado que estoy en el menú, cuando hago clic en "Habilidades", entonces la página baja hasta esa sección.

**Issue:** #2

---

## HU-03 · Pie de página con redes

**Historia:** Como visitante, quiero un pie de página con el año y los enlaces a las redes del aprendiz, para contactarlo desde cualquier parte de la página.

**Etiquetas:** historia, frontend · **Estimación:** S

**Criterios de aceptación:**


- [ ] Dado que ingreso al portafolio, cuando llego al final de la página, entonces veo el nombre del aprendiz y el año 2026.
- [ ] Dado que estoy en el pie de página, cuando reviso su contenido, entonces encuentro enlaces a las redes sociales del aprendiz.
- [ ] Dado que hago clic en una red social, cuando se abre el enlace, entonces aparece en una nueva pestaña.

**Issue:** #3

---

## HU-04 · Enlace al repositorio en cada proyecto

**Historia:** Como reclutador, quiero que cada tarjeta de proyecto tenga un enlace a su repositorio en GitHub, para revisar el código que escribió el aprendiz.

**Etiquetas:** historia, frontend · **Estimación:** S

**Criterios de aceptación:**

- [ ] Dado que ingreso a la sección de proyectos, cuando observo las tarjetas, entonces cada proyecto tiene un enlace llamado "Ver código".
- [ ] Dado que hago clic en "Ver código", cuando se abre GitHub, entonces veo el repositorio correspondiente al proyecto.
- [ ] Dado que selecciono el enlace de un proyecto, cuando se abre el repositorio, entonces aparece en una nueva pestaña.
**Issue:** #4

---

## HU-05 · Portafolio adaptable al celular

**Historia:** Como visitante que usa el celular, quiero que el portafolio se vea bien en pantallas pequeñas, para leerlo sin hacer zoom ni scroll horizontal.

**Etiquetas:** historia, frontend, prioridad-alta · **Estimación:** M

**Criterios de aceptación:**

- [ ] Dado que ingreso desde una pantalla de 600 píxeles o menos, cuando observo los proyectos, entonces las tarjetas aparecen en una sola columna.
- [ ] Dado que ingreso desde un celular, cuando recorro el portafolio, entonces no necesito desplazarme horizontalmente.
- [ ] Dado que utilizo el menú desde un celular, cuando selecciono sus enlaces, entonces puedo navegar sin necesidad de hacer zoom.

**Issue:** #5

---

## HU-06 · (RETO) Escribe tu propia historia

## HU-06 · Botón para volver al inicio

**Historia:**

Como visitante del portafolio, quiero tener un botón
para volver al inicio de la página, para navegar de
manera más rápida y cómoda.

**Criterios de aceptación:**

- [X] Dado que ingreso al portafolio, cuando visualizo
      la página, entonces encuentro un botón para
      volver al inicio.

- [X] Dado que estoy en la parte inferior de la página,
      cuando presiono el botón, entonces regreso
      suavemente al inicio.

- [X] Dado que ingreso desde un celular, cuando
      visualizo el botón, entonces puedo utilizarlo
      sin que interfiera con el contenido.

**Issue:** #6
