# ¿Cuánto Falta?

Aplicación web móvil para San Salvador: el pasajero consulta cuánto falta para que llegue el micro a su parada, y el motorista comparte la ubicación de la unidad en tiempo real.

Esta es una versión anterior del proyecto, construida con Supabase y Vite. El pasajero entra como invitado. El motorista inicia sesión; elegir un rol en la pantalla de inicio no otorga permisos.

## Qué hace

- **Pasajero:** elige una parada, ve la estimación de llegada y sigue el micro en un mapa Leaflet con OpenStreetMap. Puede usar su ubicación solo en el dispositivo para encontrar la parada más cercana, y planificar un viaje eligiendo un destino.
- **Motorista:** inicia sesión con Supabase Auth, confirma la ruta y transmite la posición por GPS o con un simulador. El estado se guarda en `vehicle_status` y el pasajero lo recibe por Realtime.
- **Datos:** rutas, paradas, destinos y unidades viven en PostgreSQL. Las políticas RLS permiten lectura pública del estado del vehículo y escritura solo al motorista asignado.

El esquema, las políticas, la publicación Realtime y la semilla de demostración están en [`supabase/schema.sql`](supabase/schema.sql). [`supabase/verify.sql`](supabase/verify.sql) comprueba RLS, grants y el trigger.

## Stack

- React 19, TypeScript y Vite 6
- Leaflet y OpenStreetMap
- Supabase: PostgreSQL, Auth y Realtime (`postgres_changes` sobre `vehicle_status`)
- Vitest para las pruebas de cálculo de llegada

## Requisitos

- Node.js 18 o superior y npm
- Un proyecto de [Supabase](https://supabase.com) con el SQL de [`supabase/schema.sql`](supabase/schema.sql) aplicado en el SQL Editor
- La URL del proyecto y la clave publicable (o `anon`) de Supabase

Para probar el modo motorista, creá el usuario en Authentication, desactivá el registro público y vinculalo en `public.drivers` con el bloque comentado al final de `schema.sql`. No guardes contraseñas en el repositorio.

## Puesta en marcha

```bash
npm install
cp .env.example .env
```

Completá en `.env`:

```
VITE_SUPABASE_URL=https://<tu-project-ref>.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=<tu-publishable-key>
```

Vite también lee `.env.local` si preferís ese archivo. Después:

```bash
npm run dev
```

Otros comandos: `npm run test`, `npm run typecheck`, `npm run build` y `npm run preview`.

Nunca subas `.env`, la clave `service_role` ni contraseñas. `.env.example` solo trae marcadores.

## Capturas

Selección de rol:

![Pantalla de inicio para elegir pasajero o motorista](docs/roles.png)

Vista del pasajero, con estimación de llegada y mapa:

![Vista del pasajero con estimación de llegada y mapa](docs/pasajero.png)

Inicio de sesión del motorista:

![Pantalla de inicio de sesión del motorista](docs/conductor.png)

## Versión más reciente

La versión más nueva de **¿Cuánto Falta?** está en [22Wilber22/SupaProject](https://github.com/22Wilber22/SupaProject). Demo en vivo: [https://cuantofalta-seven.vercel.app](https://cuantofalta-seven.vercel.app).

## Licencia

Este proyecto se publica bajo la licencia MIT. El texto completo está en [`LICENSE`](LICENSE).
