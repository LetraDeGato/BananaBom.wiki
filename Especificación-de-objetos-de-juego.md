# Bomba Banana
![Bomba Banana](https://github.com/LetraDeGato/BananaBom/blob/main/Concept%20art/Bomba.png?raw=true)
Creado por : Joseph Lopez

| Campo | Descripción |
|---|---|
| **Nombre / ID** | Bomba Banana · `OBJ-01` |
| **Tipo** | Objeto dinámico (explosivo) |
| **Rol en el juego** | Es la mecánica principal de ataque: elimina rivales, destruye bloques y limita el espacio. |
| **Boceto** | Banana amarilla con un envoltorio gris atado en la parte superior (la mecha) y un tallo marrón en la base. Pixel art. |
| **Atributos** | Propietario (jugador), celda de la cuadrícula, tiempo de mecha (s), alcance de la explosión (casillas), estado |
| **Estados** | `En inventario` → `Activa (mecha encendida)` → `Detonando` → `Extinguida` |

## Comportamiento dinámico

1. El jugador la coloca en el centro de su casilla actual si le quedan bombas y la casilla está libre.
2. Cuenta regresiva. La animación puede acelerarse al acercarse la detonación, para que el jugador pueda anticiparla.
3. Detona cuando el tiempo llega a 0 **o** cuando la alcanza la explosión de otra bomba (**reacción en cadena**).
4. Genera llamas hacia arriba, abajo, izquierda y derecha hasta su alcance.
5. La explosión se detiene en un muro indestructible, y en un bloque destructible lo elimina y se detiene ahí.
6. Cualquier jugador o enemigo dentro de las llamas es eliminado.
7. Al extinguirse, la bomba vuelve al inventario del propietario.

### Pseudocódigo

```text
al colocar(jugador, celda):
    si jugador.bombasRestantes > 0 y celda.libre:
        crear bomba en celda
        jugador.bombasRestantes -= 1
        iniciar temporizador(tiempoMecha)

al terminar temporizador o al recibir explosión:
    para cada dirección en [arriba, abajo, izquierda, derecha]:
        para paso de 1 a alcance:
            si celda es muro indestructible: romper
            crear llama en celda
            si celda es bloque destructible:
                destruir bloque
                romper
            si celda tiene otra bomba: detonarla
    destruir bomba
    jugador.bombasRestantes += 1
```

### Interacciones

- **Objetos:** jugador (la coloca y la sufre), bloques destructibles, muros, otras bombas (cadena), enemigos IA.
- **Scripts del repositorio:** `BombController.cs`, `Explosion.cs`, `Destructible.cs`.

---


## Enemigo 1: 
![Enemigo](https://github.com/LetraDeGato/BananaBom/blob/main/Concept%20art/Enemigo%201.png?raw=true)

Creado por : Vanessa Estefania Corredor Andrade
| Campo | Descripción |
|---|---|
| **Nombre / ID** | Gorila IA · `OBJ-03` |
| **Tipo** | Personaje controlado por IA |
| **Rol en el juego** | Oponente automático para jugar sin otros jugadores humanos. |
| **Boceto** | Gorila corpulento de frente, tonos grises y violetas, faja y muñequeras rojas. |
| **Atributos** | Velocidad, bombas máximas, alcance, radio de percepción, tiempo de reacción, estado de IA |
| **Estados de IA** | `Explorar` → `Perseguir` → `Colocar bomba` → `Huir` → `Muerto` |

### Comportamiento dinámico

1. **Explorar:** se desplaza buscando bloques o rivales.
2. **Perseguir:** si detecta a un jugador dentro del radio de percepción, se acerca.
3. **Colocar bomba:** si el rival está en línea o cerca, y **existe una ruta de escape**, coloca una bomba.
4. **Huir:** tras colocarla, o al detectar una bomba cercana, calcula las casillas peligrosas (alcance de cada bomba) y se dirige a la casilla segura más cercana.
5. Si queda atrapado o es alcanzado por una explosión, muere.

### Pseudocódigo

```text
cada decisión:
    zonasPeligrosas = casillas dentro del alcance de cada bomba activa
    si posición actual está en zonasPeligrosas:
        estado = Huir
        ruta = camino a la casilla segura más cercana
    sino si rival visible:
        si hay ruta de escape tras colocar:
            colocar bomba
            estado = Huir
        sino:
            estado = Perseguir
    sino:
        estado = Explorar
```

### Interacciones

- **Objetos:** bombas, explosiones, jugadores, bloques, cuadrícula (búsqueda de rutas).
- **Estado de implementación:** según el GDD, la IA es una funcionalidad **nueva**, sin código en el repositorio original.

---

## Tabla resumen

| ID | Objeto | Tipo | Comportamiento dinámico principal |
|---|---|---|---|
| `OBJ-01` | Bomba Banana | Explosivo | Cuenta regresiva, propagación en cruz y reacción en cadena |
| `OBJ-03` |Enemigo 1 | Enemigo | Máquina de estados: explorar, perseguir, colocar bomba y huir |