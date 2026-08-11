# Seguridad de integración de IA / LLM

## Las claves de API son solo del lado del servidor

Las claves de API de IA (OpenAI, Anthropic, Google, etc.) nunca deben aparecer en código del lado del cliente. Permiten uso ilimitado de la API a tu costa. Una clave filtrada puede vaciar miles de dólares en minutos.

- Nada de `NEXT_PUBLIC_OPENAI_API_KEY`
- Nada de claves de API en bundles de React Native / Expo
- Nada de claves de API en JavaScript del lado del cliente

Todas las llamadas a la API de IA pasan por tu backend. El cliente envía el mensaje del usuario a tu servidor; tu servidor llama a la API de IA.

## Topes de gasto

Configura topes de gasto duros en cada proveedor de API de IA:
- OpenAI: Límites de uso en el dashboard
- Anthropic: Límites de gasto en la consola
- Google: Alertas de presupuesto en Cloud Console

Además, implementa **límites de uso por usuario** en tu aplicación:
- Registra el uso de tokens por usuario en tu base de datos
- Configura topes diarios/mensuales por usuario o por tier
- Devuelve un error claro cuando se superan los límites
- No dependas solo de los topes del proveedor de IA — pueden tener demora

## Prompt injection

La entrada del usuario debe sanitizarse antes de incluirse en los prompts. Nunca concatenes entrada cruda del usuario en los prompts de sistema:

```typescript
// MAL: el usuario puede sobrescribir las instrucciones del sistema
const prompt = `You are a helpful assistant. User says: ${userInput}`;

// MEJOR: separa los mensajes de sistema y de usuario
const messages = [
  { role: 'system', content: 'You are a helpful assistant.' },
  { role: 'user', content: userInput },
];
```

Incluso con mensajes separados, ten en cuenta que un prompt injection sofisticado todavía puede ocurrir. Para aplicaciones de alto riesgo, considera:
- Validación y filtrado de entrada
- Validación de salida antes de actuar sobre las respuestas del LLM
- Limitar las capacidades del LLM (sin acceso a herramientas en chats de cara al usuario)

## La salida del LLM no es confiable

Las respuestas del LLM deben tratarse como entrada de usuario no confiable:

- **Sanitiza antes de renderizar como HTML** — la salida del LLM puede contener tags de script o event handlers
- **Nunca ejecutes la salida del LLM como código** sin sandboxing
- **Valida los parámetros de tool/function calling** — si usas function calling, valida todos los parámetros devueltos contra una allowlist y un schema antes de ejecutarlos

## Tool / Function calling

Si tu aplicación le da a un LLM acceso a herramientas (consultas a base de datos, llamadas a API, operaciones de archivos):
- Restringe las operaciones a una allowlist segura
- Valida todos los parámetros que vienen del LLM contra un schema
- Usa acceso de mínimo privilegio (solo lectura donde sea posible)
- Registra todas las invocaciones de herramientas para auditoría
- Nunca dejes que el LLM construya SQL crudo o comandos de shell a partir de entrada del usuario
