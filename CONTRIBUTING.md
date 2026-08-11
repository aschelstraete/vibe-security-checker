# Contribuir a Vibe Security

¡Las contribuciones, correcciones y mejoras son bienvenidas! Este skill está pensado como un recurso de la comunidad para hacer que el código generado por IA sea más seguro.

## Cómo contribuir

1. Haz un **fork** de este repositorio
2. **Crea una rama** para tus cambios
3. **Haz tus cambios** siguiendo las pautas de abajo
4. **Envía un pull request** con una descripción clara de qué cambiaste y por qué

## Qué contribuir

- **Nuevos patrones de vulnerabilidad** — ¿Encontraste un anti-patrón de seguridad que los asistentes de IA suelen introducir? Agrégalo al archivo de referencia correspondiente o crea uno nuevo.
- **Mejores ejemplos** — Ejemplos de código antes/después más claros ayudan a que la IA entienda qué marcar y cómo solucionarlo.
- **Correcciones** — Si algo está mal o desactualizado, por favor corrígelo.
- **Cobertura de nuevas plataformas** — El skill actualmente cubre Supabase, Firebase, Convex, Stripe, Next.js y React Native. Si tienes patrones de seguridad para otras plataformas comunes en apps vibe-coded, agrégalos.
- **Casos del mundo real** — Si viste una vulnerabilidad específica en producción que los asistentes de IA siguen introduciendo, es exactamente para eso que existe este skill.

## Pautas

- **Sé conciso.** El markdown debe poderse escanear rápido. Usa oraciones cortas y ejemplos de código en vez de explicaciones largas.
- **Explica el "por qué".** No digas solo "no hagas X" — explica qué puede hacer un atacante si haces X. Esto ayuda a la IA a entender la gravedad y tomar mejores decisiones.
- **Enfócate en patrones generados por IA.** Esto no es una checklist de seguridad general. Enfócate en errores que los asistentes de código con IA cometen específica y repetidamente.
- **Prueba tus cambios.** Si es posible, verifica que un asistente de IA realmente detecte el problema con tus instrucciones actualizadas.
- **Un tema por archivo de referencia.** Si estás agregando una nueva categoría, crea un archivo nuevo en `references/` y agrega un paso al proceso de auditoría en `SKILL.md`.

## Código de conducta

Sé amable, sé constructivo, sé útil. Todos estamos acá para hacer que las apps vibe-coded sean más seguras.

## Licencia

Al contribuir, aceptas que tus contribuciones estarán licenciadas bajo la Licencia MIT.
