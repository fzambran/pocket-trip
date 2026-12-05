# Plan de desarrollo — PocketTrip 🧳

## Contexto
Queremos crear **PocketTrip**, una app móvil (iOS y Android) para planificar viajes: ver próximos viajes, crear viajes con destino y fechas, y gestionar actividades dentro de cada viaje. Todo se guarda en el teléfono (sin servidor ni cuentas). La construiremos paso a paso con un agente de IA y la probaremos en simuladores.

Estado actual: la carpeta `pocket-trip/` solo tiene `README.md` y un repositorio git. Node 22 y npm 10 ya están instalados. Empezamos desde cero.

> Nota: "con IA" se interpreta como *construida con ayuda de un agente de IA*. La app en sí no llama a ningún modelo de IA en esta primera versión (no hay backend para guardar una API key de forma segura). Se deja como mejora futura.

---

## Stack y decisiones (explicadas para principiantes)

| Pieza | Qué es | Por qué |
|---|---|---|
| **Expo (SDK más reciente)** | Kit que simplifica crear apps React Native | Un solo código para iOS y Android, sin configurar Xcode/Android Studio a mano |
| **TypeScript** | JavaScript con tipos | Detecta errores antes de ejecutar |
| **Expo Router** | Navegación basada en archivos | Cada archivo en `app/` = una pantalla |
| **AsyncStorage** (`@react-native-async-storage/async-storage`) | Almacén clave-valor en el dispositivo | Simple, suficiente para pocos datos, funciona igual en iOS/Android |
| **React Context + `useReducer`** | Estado global sin librerías extra | Fácil de entender; evita añadir Redux/Zustand |
| **`@react-native-community/datetimepicker`** | Selector de fechas nativo | Fechas de inicio/fin del viaje |
| **`expo-crypto`** (`randomUUID`) | IDs únicos | Identificar viajes y actividades |

---

## Estructura de carpetas

```
pocket-trip/
├── app/                        ← pantallas (Expo Router)
│   ├── _layout.tsx             ← layout raíz: Provider de datos + Stack
│   ├── index.tsx               ← Inicio: lista de próximos viajes
│   └── trip/
│       ├── new.tsx             ← Crear viaje (modal)
│       └── [id]/
│           ├── index.tsx       ← Detalle del viaje + actividades
│           └── activity/new.tsx← Añadir actividad (modal)
├── src/
│   ├── types.ts                ← tipos Trip y Activity
│   ├── storage/tripStorage.ts  ← leer/guardar en AsyncStorage
│   ├── context/TripsContext.tsx← estado global + acciones
│   ├── components/             ← TripCard, ActivityItem, EmptyState, Button, DateField
│   ├── theme/                  ← colores, espaciados, tipografía
│   └── utils/dates.ts          ← formateo y cálculo "faltan X días"
└── assets/                     ← icono, splash
```

## Modelo de datos (`src/types.ts`)

```ts
type Activity = {
  id: string;
  title: string;
  date?: string;      // ISO, opcional
  time?: string;      // "14:30", opcional
  notes?: string;
  done: boolean;
  createdAt: string;
};

type Trip = {
  id: string;
  destination: string;
  startDate: string;  // ISO "2026-12-20"
  endDate: string;
  emoji?: string;     // decoración (✈️ 🏖️ 🏔️)
  activities: Activity[];
  createdAt: string;
};
```
Se guarda todo bajo una sola clave: `pockettrip:trips:v1` (el `v1` permite migraciones futuras).

---

## Fases de desarrollo

Cada fase termina con algo **visible y probado en el simulador** antes de pasar a la siguiente.

### Fase 0 — Preparar el entorno (≈30 min)
1. Instalar **Xcode** (App Store) → abrirlo una vez y aceptar licencias → instalar un simulador de iPhone.
2. Instalar **Android Studio** → crear un emulador (Device Manager, p. ej. Pixel 8).
3. (Opcional) Instalar **Expo Go** en tu teléfono real.
4. Verificar: `xcrun simctl list devices` y `emulator -list-avds`.

### Fase 1 — Crear el proyecto base (≈20 min)
1. `npx create-expo-app@latest` dentro de `pocket-trip/` (plantilla por defecto: TypeScript + Expo Router ya incluidos). Conservar el `README.md` y el `.git` existentes.
2. Ejecutar `npm run reset-project` para limpiar el ejemplo.
3. Instalar dependencias con `npx expo install` (garantiza versiones compatibles):
   `@react-native-async-storage/async-storage @react-native-community/datetimepicker expo-crypto`
4. Configurar `app.json`: nombre "PocketTrip", `slug`, `scheme: "pockettrip"`, `bundleIdentifier` / `package`.
5. Arrancar: `npx expo start` → pulsar `i` (iOS) y `a` (Android). ✅ Ver "Hola PocketTrip".
6. Primer commit.

### Fase 2 — Tema visual y componentes base (≈1 h)
- `src/theme/`: paleta (p. ej. azul océano primario, coral de acento, fondos claros), espaciados, radios, tamaños de texto; soporte modo claro/oscuro con `useColorScheme`.
- Componentes reutilizables: `Button`, `TextField`, `DateField`, `EmptyState`, `Card`.
- ✅ Pantalla de prueba mostrando los componentes en ambos simuladores.

### Fase 3 — Datos y persistencia (≈1 h)
- `src/types.ts` con los tipos.
- `src/storage/tripStorage.ts`: `loadTrips()` y `saveTrips(trips)` con `JSON.parse/stringify` y `try/catch`.
- `src/context/TripsContext.tsx`:
  - `useReducer` con acciones: `ADD_TRIP`, `DELETE_TRIP`, `ADD_ACTIVITY`, `TOGGLE_ACTIVITY`, `DELETE_ACTIVITY`, `LOAD`.
  - Al montar: carga desde AsyncStorage; tras cada cambio: guarda.
  - Hook `useTrips()` para usar en pantallas.
- Envolver la app con el Provider en `app/_layout.tsx`.
- ✅ Datos de prueba temporales que sobreviven al cerrar/reabrir la app.

### Fase 4 — Pantalla de inicio (`app/index.tsx`) (≈1 h)
- Encabezado "Mis viajes" + saludo.
- `FlatList` de `TripCard`: emoji, destino, rango de fechas, "Faltan 12 días" / "En curso", barra de progreso de actividades (3/7).
- Orden: próximos primero (por `startDate`); sección colapsada "Viajes pasados".
- `EmptyState` amigable si no hay viajes.
- Botón flotante "+" → navega a `/trip/new`.
- ✅ Lista visible y navegación funcionando.

### Fase 5 — Crear viaje (`app/trip/new.tsx`) (≈1 h)
- Presentación como **modal** (`presentation: 'modal'` en el Stack).
- Campos: destino (texto), fecha inicio, fecha fin, selector de emoji.
- Validaciones: destino no vacío; fin ≥ inicio; mensajes claros.
- Guardar → `ADD_TRIP` → volver al inicio.
- `KeyboardAvoidingView` para que el teclado no tape campos.
- ✅ Crear viaje, cerrar app, reabrir → sigue ahí.

### Fase 6 — Detalle del viaje (`app/trip/[id]/index.tsx`) (≈1,5 h)
- Cabecera: emoji grande, destino, fechas, duración, progreso.
- Lista de actividades agrupadas por día (o "Sin fecha").
- `ActivityItem`: checkbox para marcar como hecha (tachado + atenuado), toque largo / swipe para eliminar con confirmación (`Alert`).
- Botón "Añadir actividad" → `/trip/[id]/activity/new`.
- Menú para eliminar el viaje (con confirmación).
- Manejar `id` inexistente (mensaje + volver).
- ✅ Completar/descompletar y borrar actividades persiste.

### Fase 7 — Añadir actividad (≈45 min)
- Modal con título (obligatorio), fecha (limitada al rango del viaje), hora y notas opcionales.
- Guardar → `ADD_ACTIVITY` → volver al detalle.
- ✅ Nueva actividad aparece en el día correcto.

### Fase 8 — Pulido "atractivo" (≈1,5 h)
- Microinteracciones: `expo-haptics` al completar actividades; animación sutil del checkbox (`react-native-reanimated`, ya incluido en la plantilla).
- Iconos con `@expo/vector-icons` (incluido).
- Icono de la app y pantalla splash propios.
- Revisar safe areas (notch, barra de Android), modo oscuro, textos largos, accesibilidad (`accessibilityLabel`, tamaños táctiles ≥ 44 pt).

### Fase 9 — Pruebas y calidad (≈1 h)
- `npx tsc --noEmit` (tipos) y `npx expo lint`.
- Tests unitarios con **jest-expo** para lo que más importa: el reducer y `utils/dates.ts`.
- Recorrido manual completo en iOS y Android (ver checklist abajo).

---

## Cómo trabajará el agente de IA con los simuladores
1. El agente arranca Metro: `npx expo start` (en segundo plano).
2. Abre la app en simuladores: `npx expo start --ios` / `--android`, o `xcrun simctl` / `adb`.
3. Toma capturas para verificar visualmente cada fase: `xcrun simctl io booted screenshot shot.png` y `adb exec-out screencap -p > shot.png`.
4. Revisa errores en la salida de Metro y los corrige.
5. Commit al final de cada fase con un mensaje claro → fácil volver atrás si algo falla.

Consejo para principiantes: pide al agente **una fase a la vez**, revisa la captura y luego continúa.

---

## Verificación final (checklist end-to-end)
En **iOS y Android**:
- [ ] Sin viajes → se ve el estado vacío.
- [ ] Crear viaje con destino y fechas → aparece en inicio con "Faltan X días".
- [ ] Validación: fin antes de inicio muestra error.
- [ ] Abrir viaje → añadir 3 actividades → marcar 1 como hecha → progreso 1/3.
- [ ] Cerrar la app por completo y reabrir → todo sigue igual.
- [ ] Borrar actividad y borrar viaje (con confirmación).
- [ ] Modo oscuro y teclado no rompen la interfaz.
- [ ] `npx tsc --noEmit`, `npx expo lint` y `npm test` pasan.

## Mejoras futuras (fuera de alcance ahora)
- Sugerencias de itinerario con IA (requiere backend para proteger la API key).
- Edición de viajes/actividades, fotos del destino, notificaciones recordatorio.
- Migrar a SQLite (`expo-sqlite`) si los datos crecen; sincronización en la nube y cuentas.
- Publicación con EAS Build en App Store / Google Play.
