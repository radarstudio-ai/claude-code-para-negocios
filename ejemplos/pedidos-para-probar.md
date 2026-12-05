# Pedidos para probar el kit

Abre la carpeta del kit en Claude Code y escribe cualquiera de estos pedidos, tal cual:

1. **Presupuesto:** «Arma un presupuesto para Laura Gómez: service completo para 2 bicicletas, las busca el taller».
2. **Responder a un cliente:** «Respóndele a este mensaje: "Hola, ¿cuánto sale arreglar los frenos? ¿Para el sábado está?"».
3. **Corregir y que aprenda:** «Te olvidaste de aclarar que la garantía no cubre las piezas gastadas. Anótalo para siempre».
4. **Seguimiento:** «Laura no contestó el presupuesto. Prepárame el seguimiento».
5. **Pendientes:** «¿Qué tengo pendiente esta semana?».

Fíjate que el agente:
- usa solo los precios de `contexto/negocio.md`, y si falta uno, te lo pregunta;
- guarda cada trabajo en `proyectos/` con la fecha;
- **nunca envía nada**: te deja el borrador para que lo apruebes;
- después de una corrección, la anota en `memoria/correcciones.md` y no repite el error.
