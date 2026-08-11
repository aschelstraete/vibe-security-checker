# Control de acceso a la base de datos

Esta es la fuente #1 de vulnerabilidades críticas en apps vibe-coded. Los asistentes de IA generan rutinariamente esquemas de base de datos sin control de acceso adecuado, dejando tablas enteras expuestas.

## Row-Level Security (RLS) de Supabase

### Habilita RLS en cada tabla

Las tablas creadas vía SQL Editor o migraciones tienen RLS **deshabilitado por defecto**. Una tabla sin RLS es completamente legible y editable por cualquiera que tenga la anon key (que es pública). Ejecuta esto en cada migración para detectar tablas que se hayan pasado por alto:

```sql
DO $$ DECLARE r RECORD;
BEGIN
  FOR r IN SELECT tablename FROM pg_tables WHERE schemaname = 'public'
  LOOP
    EXECUTE format('ALTER TABLE public.%I ENABLE ROW LEVEL SECURITY;', r.tablename);
  END LOOP;
END $$;
```

### Políticas de RLS peligrosas

**Nunca uses `USING (true)` o `USING (auth.uid() IS NOT NULL)` en SELECT/UPDATE/DELETE.** Esto le permite a cualquier usuario autenticado acceder a todas las filas de la tabla. Siempre limita el acceso al dueño de la fila:

```sql
-- MAL: cualquier usuario logueado puede leer todas las filas
CREATE POLICY "Users can view data" ON public.documents
  FOR SELECT TO authenticated USING (true);

-- MAL: cualquier usuario logueado puede leer todas las filas
CREATE POLICY "Users can view data" ON public.documents
  FOR SELECT TO authenticated USING (auth.uid() IS NOT NULL);

-- BIEN: los usuarios solo pueden leer sus propias filas
CREATE POLICY "Users can view own data" ON public.documents
  FOR SELECT TO authenticated USING ((SELECT auth.uid()) = user_id);
```

### Falta de WITH CHECK

Siempre incluye `WITH CHECK` en las políticas de INSERT y UPDATE. Sin esto, un usuario puede reasignar la propiedad de una fila o insertar filas como si fuera otro usuario:

```sql
-- MAL: el usuario puede hacer UPDATE de user_id al ID de otra persona
CREATE POLICY "Users can update tasks" ON public.tasks
  FOR UPDATE TO authenticated USING ((SELECT auth.uid()) = user_id);

-- BIEN: WITH CHECK evita cambiar user_id
CREATE POLICY "Users can update tasks" ON public.tasks
  FOR UPDATE TO authenticated
  USING ((SELECT auth.uid()) = user_id)
  WITH CHECK ((SELECT auth.uid()) = user_id);
```

### Campos sensibles en tablas accesibles por el usuario

Si una tabla `profiles` permite que los usuarios hagan UPDATE de su propia fila, pueden fijar `is_admin = true`, `credits = 99999`, o `subscription_tier = 'enterprise'`. Soluciones:

- **Opción A:** Mueve los campos sensibles a una tabla en un schema `private` que no esté expuesto vía PostgREST. Accede a ellos mediante funciones `SECURITY DEFINER`.
- **Opción B:** Usa privilegios a nivel de columna:
  ```sql
  REVOKE UPDATE ON profiles FROM authenticated;
  GRANT UPDATE (display_name, avatar_url) ON profiles TO authenticated;
  ```

### Tablas relacionadas olvidadas

Las tablas de unión (junction tables), los logs de auditoría y las tablas de metadata frecuentemente carecen de RLS aunque la tabla principal sí lo tenga. Cada tabla expuesta vía la API REST necesita sus propias políticas. Si una tabla tiene RLS habilitado pero no tiene políticas definidas, bloquea todo el acceso — lo cual es seguro, pero puede causar bugs sutiles.

### Funciones SECURITY DEFINER

Las funciones `SECURITY DEFINER` evitan el RLS por completo. Si se crean en el schema `public`, son invocables vía la API REST por cualquiera. Siempre:
- Mantenlas en un schema `private`
- Configura `SET search_path = ''`
- Valida todas las entradas dentro de la función

### Storage Buckets

Los storage buckets necesitan sus propias políticas. Sin ellas, cualquier usuario autenticado puede subir, leer o eliminar cualquier archivo. Limita las subidas a la carpeta del UID del usuario:

```sql
CREATE POLICY "Users upload to own folder"
  ON storage.objects FOR INSERT TO authenticated
  WITH CHECK (
    bucket_id = 'avatars'
    AND (storage.foldername(name))[1] = (SELECT auth.uid())::TEXT
  );
```


## Reglas de Seguridad de Firebase

### Las reglas por defecto son peligrosas

Nunca despliegues esto:
```
// MAL: legible y escribible por cualquiera
allow read, write: if true;

// MAL: cualquier usuario logueado puede acceder a todo
allow read, write: if request.auth != null;
```

Siempre valida la propiedad:
```
allow read, write: if request.auth.uid == userId;
```

### Protección a nivel de campo

Sin restringir qué campos pueden modificar los usuarios, pueden fijar `isAdmin: true` o `credits: 99999`:

```
// BIEN: restringe los campos modificables en UPDATE
allow update: if request.auth.uid == userId
  && request.resource.data.diff(resource.data)
     .affectedKeys()
     .hasOnly(['displayName', 'avatarUrl']);
```

### La trampa de las subcolecciones

Las subcolecciones **NO** están protegidas por las reglas del padre. Cada subcolección necesita sus propias reglas explícitas. Los asistentes de IA suelen pasar esto por alto.

### Validación de datos

Valida los tipos de datos y los tamaños en las escrituras:
```
allow create: if request.resource.data.displayName is string
  && request.resource.data.displayName.size() <= 50;
```

Impón timestamps del servidor:
```
allow create: if request.resource.data.createdAt == request.time;
```

### Verificación de roles

Usa custom claims (`request.auth.token.role`) en vez de consultar un documento de usuarios. Los custom claims no pueden ser manipulados por el usuario y no requieren lecturas adicionales.

### Reglas de Cloud Storage

Deben validar `contentType`, `size` y la propiedad del path. Sin esto, los usuarios pueden subir ejecutables o guardar archivos en los paths de otros usuarios.


## Convex

- Cada `query` y `mutation` pública debe llamar a `ctx.auth.getUserIdentity()` y manejar el caso sin autenticar.
- Las mutations deben verificar la propiedad — verificar la autenticación no es suficiente. Verifica que el usuario sea dueño del recurso específico que está modificando.
- Las funciones que solo se llaman internamente deben usar `internalQuery` / `internalMutation` / `internalAction`, no `query` / `mutation`. Las funciones públicas son invocables por cualquiera.
