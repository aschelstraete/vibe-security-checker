<p align="center">
    <img src="https://img.shields.io/badge/security-vibe--coded%20apps-DC2626.svg" alt="Seguridad para apps vibe-coded" />
    <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="Licencia MIT" />
    <a href="https://twitter.com/raroque">
        <img src="https://img.shields.io/badge/Contact-@raroque-95a5a6.svg?style=flat" alt="Twitter: @raroque" />
    </a>
</p>

<h1 align="center">Vibe Security - Skill de Agente para Asistentes de Código con IA</h1>

Un skill de agente que ayuda a proteger apps "vibe-coded" (o, honestamente, cualquier app) frente a patrones comunes de vulnerabilidades de seguridad. Creado por [Chris Raroque](https://www.youtube.com/@raroque) ([@raroque](https://twitter.com/raroque)) en colaboración con sus colegas de [Aloa](https://aloa.co).

> Esta es una traducción al español, mantenida por la comunidad, del repositorio original [vibe-security-skill](https://github.com/raroque/vibe-security-skill) de Chris Raroque. El skill funciona exactamente igual; solo cambia el idioma del contenido.

Los asistentes de IA son excelentes construyendo funcionalidades rápido, pero consistentemente fallan en seguridad: hardcodean secretos, se saltan la seguridad a nivel de fila (row-level security), confían en precios enviados por el cliente, guardan tokens en localStorage. Este skill detecta esos patrones antes de que lleguen a producción.

**¿Necesitas ayuda construyendo apps con IA, agentes personalizados, o implementando IA en tu empresa?** Trabaja con Chris y el equipo de [Aloa](https://aloa.co).

## Contexto

Este skill fue creado específicamente para abordar los problemas de seguridad que aparecen una y otra vez en aplicaciones "vibe-coded". Cuando construyes rápido con IA, los fundamentos de seguridad se saltan, y muchas veces son los propios asistentes de IA los que introducen las vulnerabilidades. Este skill le da a tu agente el conocimiento necesario para detectar y prevenir esos patrones.

Usa el formato [Agent Skills](https://agentskills.io/home), así que funciona con Claude Code, OpenAI Codex y otros agentes compatibles.

Las reglas de seguridad están organizadas como archivos de referencia que el agente carga según las tecnologías que use tu proyecto. Si usas Supabase, revisa las políticas de RLS. Si usas Stripe, revisa los flujos de pago. Si usas React Native, revisa que no haya secretos en el bundle de JS. Sin gastar contexto en revisiones irrelevantes.

## Instalar Vibe Security

### Claude Code

```bash
npx skills add https://github.com/aschelstraete/vibe-security-checker --skill vibe-security
```

Si `npx` no está disponible, instala Node.js primero: `brew install node` (macOS) o descárgalo desde [nodejs.org](https://nodejs.org).

### OpenAI Codex

```bash
npx skills add https://github.com/aschelstraete/vibe-security-checker --skill vibe-security
```

Selecciona "Codex" cuando te pregunte por la plataforma del agente.

### Instalación manual (Claude Code)

Clona este repo y copia la carpeta `vibe-security/` a tu proyecto o a tu directorio global de skills:

```bash
# A nivel de proyecto (aplica a un solo proyecto)
cp -r vibe-security/ .claude/skills/vibe-security/

# Global (aplica a todos los proyectos)
cp -r vibe-security/ ~/.claude/skills/vibe-security/
```

## Usar Vibe Security

**Claude Code:** Usa `/vibe-security` para lanzar una auditoría de seguridad completa, o simplemente pídelo con tus palabras: "revisa mi código en busca de problemas de seguridad", "¿esto es seguro?", "audita este proyecto".

**Codex:** Usa `$vibe-security` o describe lo que necesitas: "revisa esto en busca de vulnerabilidades", "revisa mi RLS de Supabase".

El skill también se activa automáticamente cuando estás escribiendo o revisando código que maneja autenticación, pagos, acceso a base de datos, claves de API o datos de usuarios.

## Qué revisa

| Categoría | Qué detecta |
|----------|----------------|
| **Secretos y variables de entorno** | Claves de API hardcodeadas, secretos expuestos en variables `NEXT_PUBLIC_`/`VITE_`/`EXPO_PUBLIC_`, falta de `.gitignore` |
| **Seguridad de base de datos** | RLS de Supabase deshabilitado, políticas `USING (true)`, falta de `WITH CHECK`, campos sensibles expuestos, reglas de Firebase `allow: if true`, falta de autenticación en Convex |
| **Autenticación y autorización** | `jwt.decode()` sin verificar, autenticación que depende solo del middleware, Server Actions sin proteger, tokens en localStorage |
| **Rate limiting** | Falta de límites en endpoints de auth/IA/email, contadores de rate limit manipulables por el cliente, sin topes de facturación |
| **Pagos** | Precios enviados por el cliente, falta de verificación de firma en webhooks, validaciones de suscripción desactualizadas |
| **Mobile** | Claves de API en el bundle de JS, uso de `AsyncStorage` para tokens, deep links inseguros, autenticación biométrica débil |
| **IA / LLM** | Claves de API de IA expuestas, sin topes de uso, prompt injection, renderizado inseguro de la salida |
| **Deployment** | Modo debug en producción, source maps expuestos, faltan headers de seguridad, `.git` accesible |
| **Acceso a datos** | Inyección SQL, inyección de operadores en Prisma, `$queryRawUnsafe`, mass assignment |

## Contribuir

¡Las contribuciones, correcciones y mejoras son muy bienvenidas! Esto está pensado como un recurso para la comunidad. Si encontraste un anti-patrón de seguridad que los asistentes de IA siguen introduciendo, por favor agrégalo.

Consulta [CONTRIBUTING.md](CONTRIBUTING.md) para conocer las pautas.

## Licencia

Vibe Security está disponible bajo la Licencia MIT. Consulta [LICENSE](LICENSE) para más detalles.

Creado originalmente por [Chris Raroque](https://www.youtube.com/@raroque) ([@raroque](https://twitter.com/raroque)) y el equipo de [Aloa](https://aloa.co). Traducción al español mantenida por la comunidad.
