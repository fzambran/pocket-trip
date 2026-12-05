# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Estado del proyecto

PocketTrip es una app móvil (iOS y Android) para planificar viajes: lista de próximos viajes, crear viajes (destino + fechas + emoji) y gestionar actividades dentro de cada viaje. Todo se guarda localmente en el teléfono: sin backend, sin cuentas, y la app no llama a ningún modelo de IA.

**Aún no hay código.** El repo solo contiene `README.md` y `PLAN.md`. `PLAN.md` es la fuente de verdad: define stack, estructura, modelo de datos y las fases 0–9 de desarrollo. Léelo antes de empezar cualquier fase y actualiza este archivo cuando el código real exista (comandos verificados, desviaciones del plan).

El usuario es principiante y trabaja **una fase a la vez**: cada fase termina con algo visible y verificado en simulador, y con un commit propio. No adelantes fases que no se pidieron. La documentación y los textos de la UI están en español.

## Stack previsto

Expo (SDK más reciente) + TypeScript + Expo Router (rutas basadas en archivos en `app/`). Estado global con React Context + `useReducer` (sin Redux/Zustand). Persistencia con AsyncStorage. Fechas con `@react-native-community/datetimepicker`, IDs con `expo-crypto` (`randomUUID`). Instalar dependencias nativas siempre con `npx expo install` (no `npm install`) para obtener versiones compatibles con el SDK.

## Comandos (según el plan)

- `npx expo start` — servidor Metro; `i` / `a` abren iOS / Android. También `npx expo start --ios` / `--android`.
- `npx tsc --noEmit` — chequeo de tipos.
- `npx expo lint` — lint.
- `npm test` — tests con jest-expo (reducer y `src/utils/dates.ts`). Un solo test: `npx jest path/al/archivo.test.ts -t "nombre"`.
- Capturas para verificar visualmente: `xcrun simctl io booted screenshot shot.png` (iOS) y `adb exec-out screencap -p > shot.png` (Android).

Al crear el proyecto (Fase 1) con `create-expo-app` hay que conservar el `README.md`, `PLAN.md` y `.git` existentes.

## Arquitectura prevista

- **Pantallas (`app/`)**: `_layout.tsx` envuelve todo en el Provider de datos y define el Stack; `index.tsx` (inicio), `trip/new.tsx` (modal crear viaje), `trip/[id]/index.tsx` (detalle), `trip/[id]/activity/new.tsx` (modal añadir actividad). Los modales usan `presentation: 'modal'`.
- **Flujo de datos**: las pantallas usan solo el hook `useTrips()` de `src/context/TripsContext.tsx`. El reducer maneja `LOAD`, `ADD_TRIP`, `DELETE_TRIP`, `ADD_ACTIVITY`, `TOGGLE_ACTIVITY`, `DELETE_ACTIVITY`. Al montar carga desde storage; tras cada cambio guarda. Solo `src/storage/tripStorage.ts` (`loadTrips` / `saveTrips`) toca AsyncStorage.
- **Persistencia**: todos los viajes se guardan como un único JSON bajo la clave `pockettrip:trips:v1`. El sufijo `v1` existe para migraciones: si cambia la forma de `Trip`/`Activity`, sube la versión y migra, no rompas datos guardados.
- **Modelo** (`src/types.ts`): `Trip { id, destination, startDate, endDate, emoji?, activities: Activity[], createdAt }` y `Activity { id, title, date?, time?, notes?, done, createdAt }`. Las fechas son strings ISO (`"2026-12-20"`), la hora `"14:30"`. Las actividades están anidadas dentro del viaje.
- **Reglas de negocio**: destino obligatorio y `endDate >= startDate`; la fecha de una actividad queda limitada al rango del viaje; el inicio ordena próximos viajes por `startDate` con los pasados en una sección colapsada; el detalle agrupa actividades por día (o "Sin fecha"). Borrar viajes/actividades siempre pide confirmación (`Alert`). Cálculos como "Faltan X días" / "En curso" viven en `src/utils/dates.ts`.
- **UI**: tema en `src/theme/` (claro/oscuro vía `useColorScheme`), componentes reutilizables en `src/components/`. Objetivos táctiles ≥ 44 pt y `accessibilityLabel` en controles.

## Fuera de alcance por ahora

Funciones de IA en la app, edición de viajes/actividades, fotos, notificaciones, SQLite, sincronización y publicación con EAS. No las añadas sin que se pidan.

## Idioma
- Responde siempre en español, salvo que el usuario pida otro idioma.
- Textos de la app (UI) en español de Chile: tuteo ("Crea tu viaje"), tono cercano sin modismos, fechas en formato chileno (`20-12-2026`, "20 dic").
- Código (variables, funciones, tipos) en inglés; comentarios y mensajes de commit en español.
