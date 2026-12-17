# Adivina Rick & Morty — Juego de Parejas (Flutter)

Aplicación móvil desarrollada en **Flutter** para la Práctica Obligatoria del Tema 3. Es un clásico juego de memoria (encontrar parejas) con temática de **Rick & Morty**, construido únicamente con `setState` y `go_router` (sin gestores de estado externos ni paquetes de juegos).

## Temática y tablero

- **Tablero:** rejilla de **4 columnas × 5 filas** (`GridView.builder`) = **20 cartas** (**10 parejas**).
- **Personajes incluidos:** Rick, Morty, Summer, Beth, Jerry, Birdperson, Mr. Meeseeks, Mr. Poopybutthole, Pickle Rick y Squanchy.
- Todas las cartas comienzan boca abajo y se barajan en cada partida nueva.

## Pantallas

| Pantalla | Ruta | Descripción |
| :--- | :--- | :--- |
| **Onboarding** | `/onboarding` | 3 páginas deslizables (`PageView` + `PageController`) que explican las reglas del juego, con botón **Saltar** y botón **Siguiente / Empezar**. Se muestra siempre al abrir la app. |
| **Principal (Home)** | `/` | Portada con temática Rick & Morty, acceso rápido a **Jugar** y barra inferior con las opciones **Jugar**, **Ranking**, **Tutorial** y **Más**. |
| **Juego** | `/juego` | Formulario validado para introducir el nombre del jugador, contador de intentos y tablero de 20 cartas. Al completar las 10 parejas muestra el resumen final con opciones de **Volver a jugar** o **Ver ranking**. |
| **Ranking** | `/ranking` | Muestra las partidas completadas durante la sesión actual ordenadas de menos a más intentos. |
| **Más** | `/mas` | Información sobre el proyecto y su autoría. |

## Lógica y controles clave

- **Barajado aleatorio en cada partida:** se duplican las 10 rutas de imágenes, se crea un objeto `Carta` independiente por cada una y se desordenan con `.shuffle()`.
- **Protección contra pulsaciones simultáneas (`bloqueado`):** cuando dos cartas destapadas no coinciden, se bloquea el tablero durante `800 ms` (`Future.delayed`) antes de volver a ocultarlas, impidiendo destapar una tercera carta. Se comprueba `if (!mounted) return;` tras el `await` para evitar errores si el usuario abandona la pantalla.
- **Prevención de doble toque en la misma carta:** si una carta ya está `bocaArriba` o `emparejada`, pulsarla de nuevo no hace nada ni suma intentos.
- **Contador de intentos real:** un intento equivale a destapar una pareja de cartas (2 cartas), no a un toque individual.
- **Ranking en memoria:** las partidas terminadas se guardan en una lista en memoria (`lib/models/partida.dart`) y se ordenan de menor a mayor número de intentos al entrar en `RankingScreen`. Las partidas abandonadas a mitad no se registran.

## Estructura del proyecto

```text
lib/
├── main.dart
├── config/
│   ├── menu/
│   │   └── menu_items.dart
│   └── router/
│       └── app_router.dart
├── models/
│   ├── carta.dart
│   └── partida.dart
└── presentation/
    ├── screens/
    │   ├── onboarding_screen.dart
    │   ├── home_screen.dart
    │   ├── juego_screen.dart
    │   ├── ranking_screen.dart
    │   └── mas_screen.dart
    └── widgets/
        └── carta_widgets.dart
```

*(Además se incluye `lib.zip` con la carpeta `lib/` comprimida.)*

## Requisitos y ejecución

1. Tener instalado el SDK de Flutter.
2. Instalar dependencias:
   ```bash
   flutter pub get
   ```
3. Ejecutar la aplicación:
   ```bash
   flutter run
   ```

## Autor

**Ángel Miranda Molina** — 2º DAM
