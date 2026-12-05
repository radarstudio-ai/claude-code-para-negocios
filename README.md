# Claude Code para negocios: kit inicial en español

**Un kit gratis para que el dueño de un negocio use Claude Code sin ser programador.** Le explicas tu negocio una vez y te arma presupuestos, respuestas a clientes, seguimientos y la lista de pendientes. Siempre usa tus precios reales y nunca envía nada sin tu OK.

Hecho por **[Radar Studio AI · IA para tu negocio](https://radarstudio.ai)**.

---

## Qué trae

| Carpeta o archivo | Qué guarda | Ejemplo |
|---|---|---|
| `contexto/` | **Lo que tu agente debe saber** de tu negocio | Qué vendes, precios, horarios, cómo atiendes |
| `skills/` | **Cómo hacer cada tarea**, paso a paso | Armar un presupuesto, responder a un cliente |
| `memoria/` | **Lo que debe recordar**: tus correcciones | «Siempre aclarar que el envío se cobra aparte» |
| `proyectos/` | **Los trabajos que hace**, una carpeta por cliente | `proyectos/maria-lopez/presupuesto-2026-12-05.md` |
| `CLAUDE.md` y `AGENTS.md` | **El manual del agente**: quién es y cómo usar las 4 carpetas | Es el mismo texto: Claude lee `CLAUDE.md` y otras herramientas leen `AGENTS.md` |
| `ejemplos/` | Un negocio inventado y 5 pedidos para probar en 5 minutos | Un taller de bicicletas de ejemplo |

### Las 4 skills incluidas
1. **presupuesto**: arma el presupuesto con tus precios. Si algo no tiene precio, te lo pregunta en vez de inventarlo.
2. **responder-cliente**: dos versiones de la respuesta, una corta para WhatsApp y otra completa para correo.
3. **seguimiento**: el mensaje para un presupuesto que quedó sin respuesta, sin presión ni urgencias falsas.
4. **pendientes**: revisa tus proyectos y te dice qué quedó pendiente y qué hacer hoy.

## Qué necesitas
- **Claude Code** instalado, o la app de escritorio de Claude con acceso a una carpeta. En [claude.com](https://claude.com) puedes ver qué planes lo incluyen.
- Nada más: no hay que programar, instalar nada aparte ni poner claves.

## Cómo usarlo (3 pasos)
1. **Descárgalo:** arriba de esta página, botón verde **Code** → **Download ZIP**. Descomprímelo donde quieras.
2. **Completa `contexto/negocio.md`** con tus datos reales. Lo que está entre [corchetes] lo cambias tú. Si quieres probar antes, copia ahí el contenido de `ejemplos/negocio-de-ejemplo.md`.
3. **Abre la carpeta en Claude Code** y pídele una tarea, por ejemplo: *«Arma un presupuesto para Laura Gómez con la skill de presupuesto»*. Hay más pedidos para probar en `ejemplos/pedidos-para-probar.md`. La primera vez, Claude te pide permiso para leer y guardar archivos en esa carpeta: acéptalo.

Cuando se equivoque, **corrígelo**. Él anota la corrección en `memoria/correcciones.md` y la próxima vez lo hace bien.

> **Consejo:** empieza con una sola skill. Cuando la uses 3 veces por semana sin corregirla, suma la siguiente.

## Reglas que trae puestas
- **No inventa** precios, plazos ni datos. Si algo no está en `contexto/`, pregunta.
- **No envía nada a nadie.** Te deja el borrador y espera tu aprobación.
- Guarda todo en carpetas comunes de tu computadora. Si usas Git, el `.gitignore` deja afuera tus carpetas de clientes, para que no las subas por error.

## Cómo sumar tu propia skill
Crea una carpeta en `skills/` con un archivo `SKILL.md` que diga **cuándo usarla** y **los pasos**, igual que las que vienen. Después agrégala a la lista de `CLAUDE.md`. Una buena skill es una tarea que haces todas las semanas y que siempre sigue los mismos pasos.

## Preguntas frecuentes
**¿Necesito saber programar?** No. Son archivos de texto que completas como un formulario.

**¿Mis datos se suben a algún lado?** El kit no sube nada. Tus archivos quedan en tu computadora; Claude los lee para hacer la tarea que le pides, como cualquier conversación con Claude.

**¿Sirve con otras herramientas de IA?** La estructura sí: `AGENTS.md` es el mismo manual para las herramientas que leen ese archivo. Está probado con Claude Code.

**¿Puedo usarlo en mi empresa o modificarlo?** Sí. Tiene licencia MIT: úsalo, cámbialo y compártelo.

---

## ¿Quieres que lo armemos contigo?
En **[Radar Studio](https://radarstudio.ai)** armamos agentes de IA para negocios, con tus datos y tus procesos. Este kit es el punto de partida que usamos en la clase «Tu primer agente de IA».

**Licencia:** MIT · © 2026 Radar Studio
