
El desarrollo del videojuego BananaBom se realizará a partir de un repositorio existente, disponible en GitHub:
**Repositorio base:** [https://github.com/LetraDeGato/BananaBom](https://github.com/LetraDeGato/BananaBom)
Este repositorio contiene una versión inicial del videojuego desarrollada en Unity 2020, con una escena principal denominada Bomberman y una estructura de scripts que implementa mecánicas fundamentales inspiradas en Bomberman.

La base de código incluye funcionalidades relacionadas con el movimiento de los personajes, la colocación y detonación de bombas, las explosiones, la destrucción de bloques, los objetos recolectables o _power-ups_ y la gestión de las rondas. También contempla el modo multijugador local mediante diferentes combinaciones de teclas.

El equipo tomará este proyecto como punto de partida para estudiar su estructura, comprender el funcionamiento de las mecánicas existentes, identificar errores o aspectos por mejorar y desarrollar nuevas funcionalidades de acuerdo con los objetivos académicos y el alcance establecido.

Por lo tanto, el trabajo no parte de la creación del videojuego desde cero, sino de la **revisión, adaptación, documentación y ampliación de un proyecto preexistente**. Las modificaciones realizadas por el equipo se identificarán y documentarán durante el proceso de desarrollo.

Asimismo, se distinguirán las funcionalidades heredadas del repositorio original de aquellas que sean corregidas, modificadas o implementadas por el equipo. Se conservará la referencia al repositorio de origen y se revisarán las condiciones de licencia y atribución aplicables antes de distribuir la versión modificada.
# Analisis de repósitorio

# Link repositorio
# [https://github.com/LetraDeGato/BananaBom](https://github.com/LetraDeGato/BananaBom)
# Que tiene el repositorio
Captura de juego
![](https://t90171518601.p.clickup-attachments.com/t90171518601/81f6e535-8ae9-40e8-9725-027dc256653d/image.png)![](https://t90171518601.p.clickup-attachments.com/t90171518601/0a31081d-dda1-4f8b-a7dc-66129fdab489/image.png)
## Información General
*   **Versión del motor:** Unity 2020.
*   **Estructura:** El juego completo se desarrolla dentro de una única escena llamada Bomberman.

## Sprites
![](https://t90171518601.p.clickup-attachments.com/t90171518601/efa113fe-010c-4347-96ff-342ef0889e69/image.png)

## Personajes y Controles (Multijugador Local)

| Personaje | Teclas de Movimiento | Tecla de Detonación |
| ---| ---| --- |
| Bomberman Blanco | W, A, S, D | Shift Izquierdo |
| Bomberman Rojo | Flechas | Control Derecho |
| Bomberman Negro | J, I, K, L | Shift Derecho |
| Bomberman Azul | F, T, G, H | Espacio |

## Arquitectura de Scripts

*       *   AnimatedSpriteRenderer.cs : gestiona la reproducción de animaciones 2D
    *   BombController.cs : gestiona la mecánica completa de colocación, detonación y daño de las bombas
    *   Destructible.cs :maneja el comportamiento visual final de un bloque al ser destruido y la lógica para generar objetos o recompensas (power-ups) en su lugar.
    *   Explosion.cs : controla la apariencia visual, la orientación y la duración de cada segmento individual del fuego generado por una bomba.
    *   GameManager.cs : actúa como el controlador principal del juego, gestionando el flujo general de la partida y determinando el momento en que finaliza una ronda.
    *   ItemPickup.cs : gestiona los objetos recolectables o "power-ups" que el jugador puede agarrar en el escenario para mejorar sus habilidades durante la partida
    *   MovementController.cs :Controla el movimiento direccional del jugador, la gestión de sus animaciones según hacia dónde camina y la secuencia que ocurre cuando es alcanzado por una explosión

## Objetos Recolectables (Power-ups)
*       *   ExtraBomb : para poder poner más bombas a la vez
    *   BlastRadius :para que el fuego llegue más lejos
    *   SpeedIncrease: para moverse más rápido

# Que le falta y mejoras
### Interfaz de Usuario (UI):
*   Creación de un Menú Principal.
*   Pantalla de introducción (Splash screen) del juego.
*   Pantalla de carga con transiciones.
*   Menú de configuraciones (volumen, controles, resolución).
### Mecánicas de Juego:
*   Interfaz de selección de personajes antes de iniciar la partida.
*   Opciones de modos de juego (Solitario o Multijugador).
*   Desarrollo de Inteligencia Artificial (IA) para que el jugador pueda enfrentarse con la IA.
*   Botón o menú de pausa para reiniciar la partida manualmente.
*   Las mascotas de bomberman los canjuros
*   Escenarios procedurales