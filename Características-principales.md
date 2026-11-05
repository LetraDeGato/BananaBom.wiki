# Características principales

## Características principales de BananaBom
1. **Movimiento de personajes:** permite desplazarse por el escenario y competir con otros jugadores. Se adaptará el script `MovementController.cs` y los controles de cada personaje.
2. **Bombas y explosiones:** son la mecánica principal de ataque. Se utilizarán `BombController.cs` y `Explosion.cs` para gestionar las detonaciones y sus efectos.
3. **Bloques destructibles:** permiten modificar el escenario y descubrir potenciadores. Se implementarán mediante el sistema existente `Destructible.cs`.
4. **Power-Ups:** mejoran las habilidades de los jugadores, aumentando la cantidad de bombas, su alcance o la velocidad de movimiento. Se aprovecharán los sistemas existentes de potenciadores.
5. **Multijugador local:** permite que varios jugadores compitan en un mismo equipo mediante controles independientes. Se aprovechará la configuración actual de los personajes.
6. **Enemigos con inteligencia artificial:** permitirán jugar contra oponentes controlados por la computadora. Se desarrollará una IA que gestione sus movimientos, busque rutas, coloque bombas estratégicamente y evite explosiones.
7. **Estilo artístico y animaciones:** facilita identificar personajes, bombas y explosiones. Se adaptarán los recursos visuales y AnimatedSpriteRenderer.cs.
8. **Interfaz y gestión de partidas:** facilitará iniciar partidas, seleccionar modos y gestionar las rondas. Se ampliará `GameManager.cs` y se crearán los menús necesarios.
9. **Escenarios procedurales:** ofrecerán mapas variados para aumentar la rejugabilidad. Se desarrollará un generador que distribuya obstáculos y espacios transitables de forma controlada.
> _Las mecánicas existentes se adaptarán del repositorio original, mientras que la inteligencia artificial, los menús y la generación procedural se desarrollarán como nuevas funcionalidades del proyecto._