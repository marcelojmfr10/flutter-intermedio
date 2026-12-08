# AGENTS.md — flutter_miscellaneous

Funciones nativas en Flutter: permisos, sensores, biometría, mapas, anuncios, compartir, quick actions y Pokédex.

## Stack

- Flutter
- Dart SDK ^3.13.5
- Riverpod 3.5.0
- go_router 18.1.4
- Dio 5.11.1
- Google Maps 2.19.0

## Comandos

| Comando | Uso |
|---|---|
| `flutter pub get` | Instalar dependencias |
| `flutter run` | Ejecutar |
| `flutter analyze` | Lint |
| `dart format .` | Formato |
| `flutter build apk` | Build Android |

## Estructura

| Ruta | Contenido |
|---|---|
| `lib/config/` | Router, tema y plugins (AdMob, local_auth, quick_actions, share) |
| `lib/domain/ · lib/infrastructure/` | Pokémon: datasources, repositorios, mappers |
| `lib/presentation/providers/` | Riverpod por funcionalidad |
| `lib/presentation/screens/` | Pantallas por funcionalidad |

## Arquitectura

- Capas: `domain` (entidades y contratos) ← `infrastructure` (implementaciones, mappers, modelos) ← `presentation` (UI y providers).
- Plugins nativos envueltos en `config/plugins`; estado con Riverpod; navegación con go_router.
- Orientación fija en vertical.

## Convenciones

- Plugin nuevo → wrapper en `config/plugins` + provider + pantalla + ruta.
- `snake_case` en archivos, `PascalCase` en clases; barrel files donde existan.
- Lint con `flutter_lints` (`analysis_options.yaml`).

## Precauciones

- Requiere dispositivo/emulador real para sensores, biometría, mapas y anuncios.
- Google Maps y AdMob requieren claves en la configuración nativa.

Más detalle en [README.md](./README.md).
