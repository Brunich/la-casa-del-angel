# La Casa del Ángel

Sitio web y portal privado de cuidados para una residencia de adultos mayores. Los dos están en uso con la residencia. La misma interfaz corre en web, Android e iOS.

React, TypeScript, Vite, Capacitor y Supabase. Enfermería registra alimentación, baño, actividad, medicamentos e incidentes. La familia consulta los expedientes que tiene autorizados; cada gerente administra su sede y la dirección general supervisa toda la organización. Las fotografías son privadas y se comprimen con vista previa; hay auditoría y el control de acceso se hace en el servidor.

## Ejecutar

Necesita Node.js 24 y un proyecto de Supabase propio.

```bash
npm ci
cp .env.example .env.local   # llenar con los datos de tu proyecto de Supabase
npm run dev                  # servidor local
npm test                     # pruebas de la lógica
npm run build                # compilación de producción
npm run mobile:sync          # prepara los proyectos de Android e iOS
```

El SQL para una base vacía está en `supabase/migrations`; conviene revisar el historial y las migraciones antes de aplicarlas.

## Estado y límites

- La web y el portal están publicados y los usa la residencia.
- El APK de Android de este repositorio se compila con la firma de depuración; la firma de publicación no está en el repo. iOS todavía necesita compilarse y firmarse con una cuenta de Apple.
- Las notificaciones son locales: necesitan permiso y sincronización. No hay notificaciones push desde un servidor.
- Una cuenta nueva tiene que confirmar su correo y esperar a que la dirección le asigne un rol; registrarse no da acceso a ningún expediente.

Esta copia pública no incluye la configuración privada de producción, las cuentas de proveedores, las credenciales, las capturas del portal ni datos de residentes. Para correrla hay que configurar servicios propios.
