
# Acciones que puede realizar el jugador
## Moverse por el escenario
El jugador puede desplazarse por las casillas transitables de la arena para explorar el mapa, acercarse a sus oponentes y evitar peligros.
**Ejemplo:** el jugador se mueve hacia un espacio libre para alejarse de una bomba que está a punto de explotar.
## Colocar bombas
El jugador puede colocar una bomba en una posición estratégica para atacar a sus oponentes o destruir determinados obstáculos, según las reglas del juego.
**Ejemplo:** coloca una bomba junto a un bloque destructible para abrir un camino hacia otra zona de la arena.
## Atacar mediante explosiones
Las bombas generan explosiones con un alcance determinado. Estas pueden afectar a los personajes y a los elementos del escenario según las reglas de colisión y daño definidas para el juego.
**Ejemplo:** el jugador coloca una bomba en un pasillo por el que se aproxima un oponente, intentando anticipar su movimiento.
## **Evitar las explosiones**
El jugador debe observar la ubicación de las bombas y desplazarse a una zona segura antes de que ocurra la detonación.
Ejemplo: después de colocar una bomba, se retira del área de explosión para evitar recibir daño.

## **Aprovechar los obstáculos**
El jugador puede utilizar los bloques y las paredes como elementos estratégicos. Los obstáculos pueden limitar el movimiento, bloquear rutas o modificar las posibilidades de ataque. Los bloques destructibles pueden abrir nuevos caminos si las reglas implementadas lo permiten.
Ejemplo: destruye un bloque para acceder a una zona de la arena que antes estaba bloqueada.
## Planificar estrategias de combate
El jugador debe decidir cuándo atacar, dónde colocar las bombas y cómo posicionarse para reducir el riesgo de quedar atrapado.
Ejemplo: en lugar de colocar una bomba directamente frente al oponente, la ubica en una ruta por la que espera que pase.


## Competir por la victoria

En el modo batalla, el objetivo es superar a los oponentes mediante el uso estratégico de las bombas y el dominio del escenario. La condición exacta de victoria dependerá de las reglas establecidas para la partida.
Ejemplo: el jugador evita una explosión, aprovecha la posición de su rival y consigue eliminarlo para acercarse a la victoria.

# Ciclo principal del gameplay
El ciclo de juego de BananaBom se desarrolla de la siguiente manera:
1. El jugador aparece en la arena.
2. Explora el escenario y reconoce los obstáculos y las rutas disponibles.
3. Se desplaza para buscar una posición favorable.
4. Coloca bombas para atacar o destruir obstáculos.
5. Se aleja de las zonas peligrosas y anticipa la detonación.
6. Evalúa los cambios producidos por la explosión y adapta su estrategia.
7. Repite estas acciones hasta que se cumpla la condición de victoria o finalización de la partida.