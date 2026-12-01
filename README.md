# FINDU

App para encontrar objetos y mascotas perdidas dentro de comunidades: universidades, conjuntos, empresas o barrios. Quien encuentra algo lo publica con preguntas privadas; el dueño las responde para demostrar que es suyo, hablan por el chat, acuerdan dónde verse y confirman la entrega entre los dos.

Proyecto final de **Aplicaciones Móviles** · Universidad Icesi · 2026-2. Lo desarrolla **Juan** (proyecto individual).

## Stack

- **App:** Flutter, con Clean Architecture y Bloc (`flutter_bloc`)
- **Backend:** Supabase (Auth, PostgreSQL con RLS, Storage para fotos)
- **Diseño:** prototipo interactivo en Figma, estilo Liquid Glass con la mascota Findi

## Enlaces

- Diseño y prototipo (página **App corregida**, flujo **FINDU Liquid Glass**): https://www.figma.com/design/FAhwhJ4rkuyxYau3C3WYDR
- Flujo de la app y modelo de datos: página **Flujo** del mismo archivo, y en el repo [docs/modelo-de-datos.md](docs/modelo-de-datos.md)

## Entregas

| Fecha | Entrega | Sustentación |
| --- | --- | --- |
| 27 oct | Sprint 1: interfaz | Presencial |
| 10 nov | Sprint 2: Supabase y Bloc | Presencial |
| 24 nov | Sprint 3 | Virtual |
| 30 nov | Entrega final | El profesor usa la app |

## Cómo correrlo

```bash
git clone https://github.com/Guerra230/FINDU.git
cd FINDU
flutter pub get
cp env.example.json env.json
flutter run --dart-define-from-file=env.json
```

Antes hay que crear el proyecto de Supabase y llenar `env.json` con la URL y la anon key. Los pasos están en [docs/supabase.md](docs/supabase.md).

## Generar el AAB firmado

1. Crear la llave una sola vez (guárdala, sin ella no se pueden publicar actualizaciones):
```bash
keytool -genkey -v -keystore C:/Users/<usuario>/upload-keystore.jks -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 -alias upload
```
2. Llenar `android/key.properties` (no se sube a GitHub):
```
storePassword=<contraseña>
keyPassword=<contraseña>
keyAlias=upload
storeFile=C:/Users/<usuario>/upload-keystore.jks
```
3. Generar el bundle:
```bash
flutter build appbundle --release --dart-define-from-file=env.json
```
Queda en `build/app/outputs/bundle/release/app-release.aab`.

## Estructura

```
lib/
  core/design_system/   tokens, tema, componentes Fd y Findi (ver docs/design-system.md)
  core/navigation/      rutas, barra inferior y pantallas temporales
  core/demo/            datos de ejemplo de comunidades e impulsos
  core/models/          modelo Post compartido entre features
  core/supabase/        inicialización del cliente
  core/di/              GetIt: registro de dependencias
  core/dev/             índice de pantallas para desarrollo
  features/<feature>/   domain (modelos, repositorio, usecases), data, ui y <feature>_di.dart
supabase/migrations/    esquema SQL, RLS, funciones y datos iniciales
docs/                   design system, plan del sprint, flujo de Git y prompt para IA
```

## Documentos

- [**Modelo de datos**](docs/modelo-de-datos.md)
- [**Supabase: configuración**](docs/supabase.md)
- [**Inyección de dependencias con GetIt**](docs/inyeccion-dependencias.md)
- [Design system](docs/design-system.md)
- [Sprint 1: plan y pantallas](docs/sprint-1/plan.md)
- [Cómo trabajo con Git](docs/flujo-git.md)
- [Prompt para usar IA sin dañar el proyecto](docs/prompt-ia.md)

---

Este trabajo fue apoyado con herramientas de inteligencia artificial.
