[README.md](https://github.com/user-attachments/files/27495834/README.md)
# Sistema de Gestión DotaNova

Herramienta unificada de gestión mensual: calendario, pipeline de contenido y tracker de proyectos.

## Características

- **📅 Calendario** — Vista mensual con todas las actividades del día. Haz clic en cualquier día para ver y actualizar el estado de piezas de contenido y tareas de proyecto.
- **📋 Pipeline de contenido** — Kanban por semana con 5 etapas: Pendiente → Creando → Listo → Aprobado → Publicado.
- **🗂️ Proyectos** — Tracker de proyectos con barras de progreso y seguimiento por tarea.
- **Mes a mes** — Navega entre meses con las flechas. Cada mes guarda su propio estado.
- **Cuentas en descanso** — Configura qué cuentas están activas cada mes desde ⚙ Configuración.
- **Sin servidor** — Toda la data se guarda en el navegador (localStorage). No necesita base de datos.

## Despliegue en Vercel

1. Sube este repositorio a GitHub (solo necesitas el archivo `index.html`).
2. Ve a [vercel.com](https://vercel.com) → New Project → importa tu repositorio.
3. Vercel detecta automáticamente que es un sitio estático. Haz clic en **Deploy**.
4. ¡Listo! Tu sistema estará disponible en una URL pública.

> **Nota sobre los datos:** Cada navegador tiene su propio localStorage. Si accedes desde Chrome en tu laptop y desde Safari en tu celular, los estados no se sincronizan. Para uso personal desde un solo dispositivo esto es perfecto.

## Uso mensual

### Nuevo mes
Al navegar a un mes nuevo (por ejemplo junio), el sistema arranca vacío. Para agregar contenido y tareas de junio, actualmente hay que editarlas directamente en el código (sección `SEED_DATA`). En futuras versiones se puede agregar un importador de CSV/Excel.

### Mayo 2026 (precargado)
- 40 piezas de contenido distribuidas en 4 semanas
- 18 tareas de proyecto en 5 proyectos
- Cuentas personales (IG Personal y LI Personal) en descanso
- Datos vienen del `Calendario_Mayo_2026_DotaNova.xlsx`

### Actualizar datos de otro mes
1. Abre `index.html` en un editor de texto
2. Copia el bloque `SEED_2026_05 = { ... }` y crea uno nuevo: `SEED_2026_06 = { ... }`
3. Rellena `pieces` (piezas de contenido) y `tasks` (tareas de proyecto)
4. En la función `getMonthData`, agrega: `else if (ym === '2026-06') return deepCopy(SEED_2026_06);`

## Estructura de datos

### Pieza de contenido
```js
{
  id: 's101',          // ID único
  sem: 'S1',           // Semana: S1, S2, S3, S4
  date: '2026-05-04',  // Fecha ISO: YYYY-MM-DD
  acct: 'IG Empresa',  // Cuenta: IG Empresa | IG Personal | LI Empresa | LI Personal
  fmt: 'Reel/Video',   // Formato
  pilar: 'P4',         // Pilar: P1 Liderazgo | P2 Educativo | P3 Sostenibilidad | P4 Producto | P5 Humano | P6 Recomendaciones
  title: 'Título',     // Título de la pieza
  angle: 'Ángulo',     // Ángulo editorial
  cta: 'CTA',          // Call to action
  hookA: '',           // Hook variante A (editable en el modal)
  hookB: '',           // Hook variante B (editable en el modal)
  notes: '',           // Notas de producción
  status: 'Pendiente'  // Pendiente | Creando | Listo | Aprobado | Publicado
}
```

### Tarea de proyecto
```js
{
  id: 't01',
  sem: 'S1',
  date: '2026-05-07',
  proj: '1',                  // ID del proyecto
  projName: 'Página Web',
  projColor: '#2563eb',
  tarea: 'Descripción',
  resp: 'Isabella',
  estado: 'Pendiente',        // Pendiente | En curso | Completado | Bloqueado | Pausado
  notas: ''
}
```
