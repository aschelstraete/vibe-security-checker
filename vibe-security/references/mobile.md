# Seguridad mobile (React Native / Expo)

## Sin secretos en el bundle de JavaScript

Todas las claves de API y secretos en el bundle de JavaScript son extraíbles — incluso con compilación a bytecode de Hermes. El bundle es un archivo en el dispositivo que puede leerse, decompilarse y buscarse por strings.

- Los valores de `react-native-config` quedan horneados en el bundle en tiempo de build. No son secretos.
- Los valores de `EXPO_PUBLIC_` quedan horneados en el bundle en tiempo de build. No son secretos.
- Las variables de entorno configuradas vía `eas.json` o `app.config.js` que terminan en el bundle de JS no son secretas.

El único enfoque seguro: **usar un proxy en el backend** para todas las llamadas a APIs de terceros que requieran claves secretas. La app mobile llama a tu servidor; tu servidor llama a la API de terceros con la clave.

```typescript
// MAL: clave de API en la app mobile
const response = await fetch('https://api.openai.com/v1/chat/completions', {
  headers: { 'Authorization': `Bearer ${OPENAI_API_KEY}` }
});

// BIEN: llama a tu propio backend, que guarda la clave
const response = await fetch('https://your-api.com/ai/chat', {
  headers: { 'Authorization': `Bearer ${userSessionToken}` },
  body: JSON.stringify({ message: userInput }),
});
```

## Almacenamiento seguro de tokens

- **Usa `expo-secure-store`** (Expo) o **`react-native-keychain`** (React Native puro) para los tokens de auth.
- **Nunca uses `AsyncStorage`** — es texto plano sin cifrar en disco. En un dispositivo rooteado/jailbreakeado, los tokens son trivialmente legibles.

```typescript
// MAL: texto plano en disco
await AsyncStorage.setItem('authToken', token);

// BIEN: cifrado en el keychain del dispositivo
await SecureStore.setItemAsync('authToken', token);
```

## Seguridad de deep links

Los deep links (`myapp://path?param=value`) pueden ser disparados por cualquier app o sitio web. Son una superficie de ataque:

- **Valida y sanitiza todos los parámetros.** Nunca confíes en la entrada de un deep link.
- **Nunca incluyas datos sensibles en URLs de deep links** (tokens, contraseñas, IDs de usuario que otorguen acceso).
- **No realices acciones destructivas** directamente a partir de parámetros de deep link sin confirmación del usuario.

## Autenticación biométrica

Un simple chequeo booleano de éxito de la autenticación biométrica (`isAuthenticated = true`) puede ser interceptado con herramientas como Frida en un dispositivo jailbreakeado. Una autenticación biométrica correcta debe usar **verificación criptográfica**:

1. El servidor envía un challenge (nonce aleatorio)
2. La app firma el challenge con una clave respaldada por hardware (Secure Enclave / Strongbox)
3. El servidor verifica la firma

De esta forma, incluso si se evita el chequeo biométrico, el atacante no puede forjar la firma criptográfica.
