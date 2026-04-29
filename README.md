# 🛒 SmartCart

**Compra inteligente, familia feliz**

Aplicación móvil SaaS multiplataforma (iOS + Android) para gestión de compras del supermercado en familia, con menú semanal generado por IA (Google Gemini 1.5 Flash) y sincronización en tiempo real.

---

## Índice

1. [Características](#características)
2. [Stack tecnológico](#stack-tecnológico)
3. [Requisitos previos](#requisitos-previos)
4. [Instalación paso a paso](#instalación-paso-a-paso)
   - [1. Clonar e instalar dependencias](#1-clonar-e-instalar-dependencias)
   - [2. Configurar Supabase](#2-configurar-supabase)
   - [3. Configurar Google OAuth](#3-configurar-google-oauth)
   - [4. Obtener API Key de Gemini (gratis)](#4-obtener-api-key-de-gemini-gratis)
   - [5. Desplegar Edge Functions](#5-desplegar-edge-functions)
   - [6. Configurar variables de entorno](#6-configurar-variables-de-entorno)
   - [7. Ejecutar la app](#7-ejecutar-la-app)
5. [Estructura del proyecto](#estructura-del-proyecto)
6. [Base de datos](#base-de-datos)
7. [Integración con Gemini AI](#integración-con-gemini-ai)
8. [Pantallas y flujos](#pantallas-y-flujos)
9. [Despliegue a producción](#despliegue-a-producción)
10. [Solución de problemas](#solución-de-problemas)

---

## Características

- **Lista de compras colaborativa** — múltiples miembros de la familia editan en tiempo real
- **Gestión de presupuesto** — barra animada, alerta de exceso, diferencia estimado vs real
- **Menú semanal con IA** — Gemini 1.5 Flash genera recetas dominicanas con tus ingredientes
- **Reporte PDF** — 3 páginas: resumen, detalle por categoría, extras y notas
- **Historial de períodos** — estadísticas de gasto con tendencias
- **Invitación familiar por QR** — código único de 8 caracteres o código QR
- **Notificaciones push** — inicio de período y alertas de presupuesto
- **Soporte offline** — funciona sin internet con AsyncStorage
- **Dark mode** — detección automática del sistema

---

## Stack tecnológico

| Capa | Tecnología |
|------|-----------|
| Framework | React Native + Expo (managed workflow) |
| Routing | Expo Router (file-based, tipo Next.js) |
| Backend / BaaS | Supabase (PostgreSQL + Auth + Realtime + Storage) |
| IA | Google Gemini 1.5 Flash via Edge Function |
| Auth | Google OAuth 2.0 via Supabase |
| Estado global | Zustand |
| UI | NativeWind (Tailwind CSS para RN) + Reanimated |
| PDF | expo-print + expo-sharing |
| Offline | AsyncStorage |
| Formularios | React Hook Form + Zod |

---

## Requisitos previos

Antes de empezar necesitas tener instalado:

- **Node.js** 18 o superior — [nodejs.org](https://nodejs.org)
- **npm** 9+ (viene con Node) o **yarn** 1.22+
- **Git** — [git-scm.com](https://git-scm.com)
- **Expo Go** en tu teléfono (App Store / Google Play) para probar en físico

Cuentas necesarias (todas tienen plan gratuito):

| Servicio | Para qué | URL |
|----------|----------|-----|
| Supabase | Base de datos, auth, realtime | [supabase.com](https://supabase.com) |
| Google Cloud | Google OAuth | [console.cloud.google.com](https://console.cloud.google.com) |
| Google AI Studio | API Key de Gemini (gratis) | [aistudio.google.com](https://aistudio.google.com) |

---

## Instalación paso a paso

### 1. Clonar e instalar dependencias

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/smartcart.git
cd smartcart

# Instalar todas las dependencias
npm install
```

Si usas yarn:
```bash
yarn install
```

---

### 2. Configurar Supabase

#### 2.1 Crear el proyecto

1. Ve a [supabase.com](https://supabase.com) y haz clic en **Start your project**
2. Crea una cuenta o inicia sesión con GitHub
3. Haz clic en **New project**
4. Elige un nombre (ej: `smartcart`), contraseña para la DB y región más cercana (Miami recomendado para RD)
5. Espera ~2 minutos a que el proyecto se inicialice

#### 2.2 Copiar credenciales

1. En el panel de Supabase, ve a **Settings → API**
2. Copia:
   - **Project URL** → `EXPO_PUBLIC_SUPABASE_URL`
   - **anon / public key** → `EXPO_PUBLIC_SUPABASE_ANON_KEY`

#### 2.3 Ejecutar el schema SQL

1. En Supabase, ve a **SQL Editor** (ícono de terminal en la barra izquierda)
2. Haz clic en **New query**
3. Abre el archivo `supabase/schema.sql` de este proyecto
4. Copia todo el contenido y pégalo en el editor
5. Haz clic en **Run** (ícono ▶ o `Ctrl+Enter`)
6. Deberías ver `Success. No rows returned` — esto es correcto

Esto crea automáticamente:
- Todas las tablas (families, shopping_items, categories, etc.)
- Políticas de Row Level Security (RLS) para aislamiento de datos
- Las 15 categorías predefinidas de productos dominicanos
- El trigger para crear perfiles de usuario automáticamente

#### 2.4 Verificar Realtime

1. Ve a **Database → Replication**
2. Busca la publicación `supabase_realtime`
3. Verifica que `shopping_items`, `extra_purchases` y `shopping_periods` aparezcan habilitadas
   - Si no aparecen, el SQL ya las agrega — puede tardar un momento en reflejarse

---

### 3. Configurar Google OAuth

#### 3.1 Crear proyecto en Google Cloud

1. Ve a [console.cloud.google.com](https://console.cloud.google.com)
2. En el menú superior, haz clic en **Select a project → New Project**
3. Nombre: `SmartCart` — clic en **Create**
4. Asegúrate de tener el proyecto `SmartCart` seleccionado en el menú superior

#### 3.2 Habilitar la API de Google

1. En el panel, ve a **APIs & Services → Library**
2. Busca **"Google Identity"** o **"OAuth"**
3. Haz clic en **Google Identity Services** → **Enable**

#### 3.3 Configurar pantalla de consentimiento OAuth

1. Ve a **APIs & Services → OAuth consent screen**
2. Selecciona **External** → **Create**
3. Completa:
   - App name: `SmartCart`
   - User support email: tu email
   - Developer contact: tu email
4. Haz clic en **Save and Continue** en todos los pasos siguientes
5. En **Test users**, agrega tu email de Google para pruebas

#### 3.4 Crear credenciales OAuth

Ve a **APIs & Services → Credentials → Create Credentials → OAuth 2.0 Client ID**

Necesitas crear **dos** client IDs:

**Para Android:**
- Application type: **Android**
- Name: `SmartCart Android`
- Package name: `com.smartcart.app`
- SHA-1: Para desarrollo, ejecuta en tu terminal:
  ```bash
  # macOS / Linux
  keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android

  # Windows (PowerShell)
  keytool -list -v -keystore "$env:USERPROFILE\.android\debug.keystore" -alias androiddebugkey -storepass android -keypass android
  ```
  Copia el valor **SHA1**

**Para iOS:**
- Application type: **iOS**
- Name: `SmartCart iOS`
- Bundle ID: `com.smartcart.app`

#### 3.5 Conectar Google con Supabase

1. En Supabase: **Authentication → Providers → Google**
2. Habilita el toggle
3. Pega el **Client ID** (de cualquiera de los dos) en el campo correspondiente
4. Pega el **Client Secret** (disponible en la pantalla de credenciales de Google)
5. Agrega esta URL en **Authorized redirect URIs** de Google Cloud:
   ```
   https://TU-PROYECTO.supabase.co/auth/v1/callback
   ```
   (reemplaza `TU-PROYECTO` con el ID de tu proyecto Supabase)
6. Guarda en ambos lados

---

### 4. Obtener API Key de Gemini (gratis)

Google AI Studio ofrece Gemini 1.5 Flash **de forma completamente gratuita** (sin tarjeta de crédito).

1. Ve a [aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)
2. Inicia sesión con tu cuenta de Google
3. Haz clic en **Create API Key**
4. Selecciona tu proyecto de Google Cloud (`SmartCart`) o crea uno nuevo
5. Copia la API key generada

> **Límites gratuitos de Gemini 1.5 Flash:**
> - 15 solicitudes por minuto (RPM)
> - 1,000,000 tokens por minuto
> - 1,500 solicitudes por día
> Más que suficiente para uso familiar.

> **Seguridad importante:** Esta API key **nunca va en el cliente móvil**. Se configura como secreto en Supabase Edge Functions (paso siguiente).

---

### 5. Desplegar Edge Functions

Las Edge Functions son el proxy seguro entre la app y Gemini API.

#### 5.1 Instalar Supabase CLI

```bash
# macOS (con Homebrew)
brew install supabase/tap/supabase

# Windows (con Scoop)
scoop bucket add supabase https://github.com/supabase/scoop-bucket.git
scoop install supabase

# npm (todas las plataformas)
npm install -g supabase
```

#### 5.2 Iniciar sesión en Supabase CLI

```bash
supabase login
```
Se abrirá el navegador para autenticarte.

#### 5.3 Vincular con tu proyecto

```bash
# Obtén el Project Reference ID desde: Supabase → Settings → General
supabase link --project-ref TU-PROJECT-REF
```

Cuando pida la contraseña de la base de datos, ingresa la que configuraste al crear el proyecto.

#### 5.4 Configurar el secreto de Gemini

```bash
supabase secrets set GEMINI_API_KEY=tu-api-key-de-gemini
```

Para verificar que se guardó:
```bash
supabase secrets list
```

#### 5.5 Desplegar las funciones

```bash
# Función de generación de menú
supabase functions deploy generate-menu

# Función de insights de gastos
supabase functions deploy shopping-insights
```

Deberías ver `Deployed Function generate-menu` y `Deployed Function shopping-insights`.

Para verificar que funcionan:
```bash
supabase functions list
```

---

### 6. Configurar variables de entorno

Crea el archivo `.env` en la raíz del proyecto:

```bash
# Copia la plantilla
cp .env.example .env
```

Abre `.env` con tu editor y completa:

```env
# Supabase (Settings → API en tu proyecto Supabase)
EXPO_PUBLIC_SUPABASE_URL=https://abcdefghijk.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...

# Google OAuth (Google Cloud Console → APIs & Services → Credentials)
# Usa el Client ID de iOS o Android (cualquiera sirve para Expo Go)
EXPO_PUBLIC_GOOGLE_CLIENT_ID=123456789-abc.apps.googleusercontent.com
```

> **Nota:** La `GEMINI_API_KEY` **no va aquí**. Ya la configuraste en el paso 5.4 como secreto de Supabase.

---

### 7. Ejecutar la app

```bash
# Iniciar el servidor de desarrollo
npm start
```

Expo mostrará un código QR en la terminal. Tienes varias opciones:

| Método | Cómo |
|--------|------|
| **Expo Go (recomendado)** | Escanea el QR con Expo Go en tu teléfono |
| **Android Emulator** | Presiona `a` en la terminal (requiere Android Studio) |
| **iOS Simulator** | Presiona `i` en la terminal (solo macOS, requiere Xcode) |
| **Web** | Presiona `w` en la terminal |

Para Android específicamente:
```bash
npm run android
```

Para iOS específicamente:
```bash
npm run ios
```

---

## Estructura del proyecto

```
smartcart/
│
├── app/                          # Expo Router — pantallas (como pages/ en Next.js)
│   ├── _layout.tsx               # Layout raíz: fuentes, splash, auth listener
│   ├── index.tsx                 # Entry point: redirige a login o dashboard
│   ├── onboarding.tsx            # Crear familia o unirse con código
│   ├── nueva-lista.tsx           # Modal: crear nuevo período de compras
│   ├── menu-ia.tsx               # Modal: menú semanal con Gemini IA
│   ├── (auth)/
│   │   ├── _layout.tsx
│   │   └── login.tsx             # Pantalla de login con Google OAuth
│   └── (tabs)/
│       ├── _layout.tsx           # Bottom tabs con 5 pestañas
│       ├── index.tsx             # Dashboard: resumen del período activo
│       ├── lista.tsx             # Lista de compras por categorías + realtime
│       ├── extras.tsx            # Compras adicionales no planificadas
│       ├── historial.tsx         # Historial de períodos + estadísticas + PDF
│       └── ajustes.tsx           # Config familiar, QR, presupuesto, frecuencia
│
├── components/
│   ├── ui/                       # Componentes reutilizables
│   │   ├── Button.tsx            # Botón con variantes y animación de presión
│   │   ├── Card.tsx              # Contenedor con sombra
│   │   ├── Input.tsx             # Input con label, error e ícono
│   │   ├── BudgetBar.tsx         # Barra de presupuesto animada (Reanimated)
│   │   ├── Avatar.tsx            # Foto de perfil con fallback de iniciales
│   │   └── EmptyState.tsx        # Estado vacío con ícono, texto y acción
│   └── shopping/
│       ├── ShoppingItemRow.tsx   # Fila de ítem: checkbox, precio, modal
│       └── AddItemModal.tsx      # Modal agregar/editar ítem + autocompletado
│
├── lib/
│   ├── supabase.ts               # Cliente Supabase configurado para RN
│   ├── gemini.ts                 # Cliente para las Edge Functions de Gemini
│   └── pdf.ts                    # Generación de reportes PDF en HTML
│
├── stores/                       # Estado global con Zustand
│   ├── authStore.ts              # Sesión, perfil de usuario, sign out
│   ├── familyStore.ts            # Familia, miembros, config, categorías
│   └── shoppingStore.ts         # Períodos, ítems, extras, menú IA
│
├── hooks/
│   ├── useRealtime.ts            # Suscripciones Supabase Realtime
│   ├── useAIMenu.ts              # Lógica de generación de menú con Gemini
│   ├── useShoppingPeriod.ts      # Datos del período activo + cálculos
│   └── useNotifications.ts      # Registro y manejo de push notifications
│
├── constants/
│   ├── colors.ts                 # Paleta de colores SmartCart
│   └── categories.ts            # 15 categorías dominicanas + productos típicos
│
├── types/
│   └── index.ts                  # Todos los tipos TypeScript
│
├── supabase/
│   ├── schema.sql                # Schema completo: tablas, RLS, triggers, seed
│   └── functions/
│       ├── generate-menu/        # Edge Function: menú semanal con Gemini
│       │   └── index.ts
│       └── shopping-insights/    # Edge Function: insights de gastos con Gemini
│           └── index.ts
│
├── .env.example                  # Plantilla de variables de entorno
├── app.json                      # Configuración de Expo
├── babel.config.js
├── metro.config.js               # NativeWind + Metro
├── tailwind.config.js
└── tsconfig.json
```

---

## Base de datos

### Diagrama de tablas

```
auth.users (Supabase)
    │
    ├── user_profiles (perfil extendido, push token)
    │
    ├── families (grupo familiar, invite_code)
    │   ├── family_members (usuarios ↔ familia, rol admin/member)
    │   ├── shopping_configs (frecuencia, presupuesto base)
    │   ├── shopping_periods (quincenas/semanas/meses)
    │   │   ├── shopping_items (ítems de la lista)
    │   │   └── ai_menus (menús generados por Gemini)
    │   └── extra_purchases (compras no planificadas)
    │
    └── categories (globales o por familia)
```

### Seguridad (Row Level Security)

Cada familia vive en su propio silo de datos. Las políticas RLS garantizan:

- Un usuario **solo puede ver** datos de su familia
- Solo los **admin** pueden modificar la configuración familiar
- Los **miembros** pueden gestionar ítems, extras y menús
- Los perfiles son visibles entre miembros de la misma familia

---

## Integración con Gemini AI

### Arquitectura segura

```
App móvil
    │
    │  supabase.functions.invoke('generate-menu', { items, days })
    ▼
Supabase Edge Function (Deno)
    │  ← GEMINI_API_KEY (secreto del servidor, nunca llega al cliente)
    │
    │  fetch('https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent')
    ▼
Google Gemini API
    │
    ▼  JSON con menú dominicano
App móvil (renderiza las tarjetas de días)
```

### Por qué Edge Function y no llamada directa

Si la app llamara a Gemini directamente, la API key quedaría expuesta en el bundle de la aplicación (accesible con herramientas de reverse engineering). La Edge Function actúa como proxy autenticado: solo usuarios con sesión válida de Supabase pueden invocarla.

### Función `generate-menu`

**Input:**
```json
{
  "items": "Pollo (2 libras), arroz (3 lbs), habichuelas (1 lb), plátanos (6 unidades), ...",
  "days": 7
}
```

**Output:**
```json
{
  "dias": [
    {
      "dia": 1,
      "fecha": "Lunes 5 de mayo de 2025",
      "desayuno": {
        "nombre": "Mangú con los tres golpes",
        "ingredientes": ["plátanos verdes", "huevos fritos", "salami campesino", "queso de hoja"],
        "tiempo_prep": "20 min"
      },
      "almuerzo": {
        "nombre": "La Bandera Dominicana",
        "ingredientes": ["arroz blanco", "habichuelas rojas guisadas", "pollo guisado"],
        "tiempo_prep": "45 min"
      },
      "cena": { ... },
      "merienda": { ... }
    }
  ],
  "consejos": [
    "Sofríe el ajo y la cebolla primero para potenciar el sabor del guiso",
    "Congela porciones extra de habichuelas para la próxima semana",
    "Los plátanos maduros se conservan mejor en la nevera"
  ]
}
```

### Función `shopping-insights`

Analiza estadísticas del período y genera 3 insights + 3 recomendaciones de ahorro en español dominicano.

---

## Pantallas y flujos

### Flujo de primer uso

```
Splash → Login (Google OAuth) → Onboarding
                                    ├── Crear familia → Dashboard
                                    └── Unirse con código → Dashboard
```

### Flujo de compras

```
Dashboard → Nueva Lista (configurar período, presupuesto, supermercado)
         → Lista de Compras (agregar ítems, marcar comprados, registrar precios reales)
         → Extras (registrar compras no planificadas)
         → Historial → Descargar PDF
```

### Flujo de menú IA

```
Dashboard → Menú IA → Seleccionar días (3/5/7/14)
                    → Gemini genera menú con tus ingredientes
                    → Ver tarjetas por día (desayuno/almuerzo/cena/merienda)
                    → Guardar menú para ver offline
```

---

## Despliegue a producción

### Configurar EAS (Expo Application Services)

```bash
# Instalar EAS CLI
npm install -g eas-cli

# Iniciar sesión en Expo
eas login

# Configurar EAS en el proyecto
eas build:configure
```

Esto crea el archivo `eas.json` con los perfiles de build.

### Build para iOS y Android

```bash
# Build de producción (ambas plataformas)
eas build --platform all --profile production

# Solo Android (APK / AAB)
eas build --platform android --profile production

# Solo iOS (IPA)
eas build --platform ios --profile production
```

### Publicar en las tiendas

```bash
# Subir a Google Play Store
eas submit --platform android

# Subir a Apple App Store
eas submit --platform ios
```

### Actualizaciones OTA (Over the Air)

Para actualizaciones menores sin pasar por revisión de las tiendas:

```bash
eas update --branch production --message "Fix: corrección de bug en lista"
```

---

## Solución de problemas

### Error: "Metro bundler no puede encontrar el módulo X"

```bash
# Limpiar caché de Metro
npm start -- --clear
```

### Error: "supabase.auth.signInWithOAuth failed"

Verifica que:
1. La URL de redirect en Google Cloud Console incluya `https://tu-proyecto.supabase.co/auth/v1/callback`
2. El Client ID en Supabase Auth → Google Provider sea correcto
3. El dominio de tu app (`smartcart://`) esté en los URIs autorizados

### Error: "Edge Function returned non-2xx status: 500"

```bash
# Ver logs en tiempo real de las Edge Functions
supabase functions serve generate-menu --env-file .env.local

# O ver logs en el dashboard de Supabase
# Supabase → Functions → generate-menu → Logs
```

Causas comunes:
- `GEMINI_API_KEY` no configurada: `supabase secrets set GEMINI_API_KEY=...`
- Quota de Gemini agotada (1,500 req/día gratis): esperar hasta el día siguiente

### Error: "No se pudo generar el PDF"

`expo-print` requiere que la app tenga permiso de escritura en almacenamiento. En Android 13+ esto ya no es necesario. Si ocurre en versiones anteriores, agrega `WRITE_EXTERNAL_STORAGE` en `app.json`.

### La lista no se actualiza en tiempo real

Verifica que las tablas estén en la publicación de Realtime:
```sql
-- Ejecutar en Supabase SQL Editor
SELECT * FROM pg_publication_tables WHERE pubname = 'supabase_realtime';
```

Si no aparecen:
```sql
ALTER PUBLICATION supabase_realtime ADD TABLE shopping_items;
ALTER PUBLICATION supabase_realtime ADD TABLE extra_purchases;
```

### "Invalid login credentials" al usar Google OAuth

En desarrollo con Expo Go, el OAuth puede requerir configuración adicional. Usa el **Expo Auth Session** o prueba directamente en un build de desarrollo:

```bash
eas build --profile development --platform android
```

---

## Variables de entorno — resumen

| Variable | Dónde configurar | Descripción |
|----------|-----------------|-------------|
| `EXPO_PUBLIC_SUPABASE_URL` | `.env` | URL del proyecto Supabase |
| `EXPO_PUBLIC_SUPABASE_ANON_KEY` | `.env` | Clave pública de Supabase |
| `EXPO_PUBLIC_GOOGLE_CLIENT_ID` | `.env` | Client ID de Google OAuth |
| `GEMINI_API_KEY` | `supabase secrets set` | API key de Google AI Studio (solo servidor) |

---

## Créditos y licencia

Construido con:
- [Expo](https://expo.dev) — framework para React Native
- [Supabase](https://supabase.com) — backend open source
- [Google Gemini](https://ai.google.dev) — IA generativa gratuita
- [NativeWind](https://www.nativewind.dev) — Tailwind CSS para RN

**MIT License** © 2025 SmartCart

---

*Hecho con amor para familias dominicanas 🇩🇴*
*SmartCart — Compra inteligente, familia feliz*
#   s m a r t c a r t  
 