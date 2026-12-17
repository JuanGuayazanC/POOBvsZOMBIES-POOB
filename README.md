# POOBvsZOMBIES

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Juego de estrategia en Java, tipo *tower defense*: plantas contra zombis, con modos entre jugadores y máquinas, recursos y partidas guardadas.

## El problema

El proyecto final de Programación Orientada a Objetos pedía un juego completo que pusiera a prueba el diseño orientado a objetos: herencia y polimorfismo entre muchos tipos de personajes, varios modos de juego sobre la misma lógica, persistencia y una interfaz gráfica separada del dominio.

## La propuesta

Un juego inspirado en el género *tower defense*: las plantas defienden su lado del tablero con soles y los zombis atacan con cerebros.

- **Modos de juego:** jugador contra jugador, jugador contra máquina y máquina contra máquina. Las máquinas tienen tres comportamientos: original, inteligente y estratégico.
- **Personajes:** Peashooter, Sunflower, WallNut, PotatoMine y ECIPlant como plantas; Basic, Conehead, Buckethead, Brainstein y ECIZombie como zombis.
- **Recursos:** soles para las plantas y cerebros para los zombis, con su generación en el tiempo.
- **Partidas guardadas:** se guardan y se abren desde un archivo, con su puntaje.

## Arquitectura

```mermaid
flowchart LR
    Start[presentation.Start] --> Select[Select: modo y personajes]
    Select --> Game[Game y GamePvsMO, GameMSvsMS…]
    Game -->|acciones del jugador| GM[domain.GameManager*]
    GM --> Board[Board y Cell]
    GM --> Chars[Plant / Zombies y sus subclases]
    GM -->|guardar y abrir| File[(Archivo de partida)]
```

Dos capas: `domain` tiene toda la lógica del juego y `presentation` solo la interfaz Swing, las imágenes y el audio.

**Decisiones clave:**
- **Un `GameManager` por modo de juego** (`GameManagerPvsMO`, `GameManagerMIvsMO`, `GameManagerMSvsMS`…): cada modo tiene sus propias reglas de turno y de máquina, sin condicionales dentro de una sola clase.
- **Personajes por herencia:** `Character` → `Plant` / `Zombies` → cada personaje, con interfaces de comportamiento (`Attacking`, `Defensive`, `Support`, `Generate`, `Movement`, `Evolve`).

## Tecnologías

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Swing](https://img.shields.io/badge/Swing-ED8B00?style=flat-square) ![JUnit 5](https://img.shields.io/badge/JUnit%205-25A162?style=flat-square&logo=junit5&logoColor=white)

## Estructura del proyecto

```
📦 POOBvsZOMBIES-POOB
 ┣ 📂 docs/diseno/
 ┃ ┗ 📄 POOBvsZOMBIES.asta          # Diagramas de clases (Astah)
 ┣ 📂 src/
 ┃ ┣ 📂 domain/                     # Lógica: tablero, personajes, recursos, un GameManager por modo
 ┃ ┃ ┣ 📜 GameManager.java          # Modo jugador contra jugador; guardar y abrir partidas
 ┃ ┃ ┣ 📜 Character.java            # Clase base de plantas y zombis
 ┃ ┃ ┗ 📜 POOBvsZOMBIESException.java # Errores del juego
 ┃ ┣ 📂 presentation/               # Interfaz Swing
 ┃ ┃ ┣ 📜 Start.java                # Punto de entrada
 ┃ ┃ ┣ 📜 Select.java               # Selección de modo y personajes
 ┃ ┃ ┣ 📜 AudioManager.java         # Música de fondo
 ┃ ┃ ┗ 📂 resources/                # Imágenes, GIF y audio (unos 84 MB)
 ┃ ┗ 📂 test/
 ┃   ┗ 📜 GameTest.java             # 5 pruebas de la interfaz con JUnit 5
 ┣ ⚙️ .gitignore                    # Excluye compilados
 ┣ 📄 LICENSE                       # Licencia MIT
 ┗ 📄 README.md                     # Este archivo
```

## Requisitos

- Java 8 o superior (JDK).
- JUnit 5, solo para las pruebas.

Probado con: compila con Java 23 el 2026-12-16.

## Ejecución

```bash
git clone https://github.com/JuanGuayazanC/POOBvsZOMBIES-POOB.git
cd POOBvsZOMBIES-POOB
javac -encoding utf-8 -d bin src/domain/*.java src/presentation/*.java
java -cp bin presentation.Start
```

> [!IMPORTANT]
> Se ejecuta desde la raíz del repositorio: las imágenes y el audio se cargan con rutas como `src/presentation/resources/...`.

También se puede abrir en IntelliJ IDEA, Eclipse o BlueJ y ejecutar la clase `presentation.Start`.

## Cómo se usa

1. En la pantalla de inicio se elige el modo: jugador contra jugador, jugador contra máquina o máquina contra máquina.
2. Cada lado escoge sus personajes.
3. Las plantas se colocan gastando soles y los zombis gastando cerebros; los zombis avanzan por las filas del tablero.
4. La partida se puede guardar y abrir desde un archivo.

## Pruebas

Las pruebas están en [`src/test/GameTest.java`](src/test/GameTest.java): 5 pruebas con JUnit 5 que revisan que la interfaz del tablero se arme bien (tablero, paneles de plantas, zombis y puntos). Se ejecutan desde el IDE, con JUnit 5 en el *classpath*.

Necesitan: un entorno con pantalla, porque crean componentes Swing.

## Problemas comunes

| Síntoma | Solución |
|---|---|
| El juego abre sin imágenes ni sonido | Ejecútalo desde la raíz del repositorio, no desde `src/` ni `bin/`. |
| Las pruebas no compilan | Agrega JUnit 5 al proyecto en tu IDE. |
| Tildes rotas al compilar | Compila con `-encoding utf-8`. |

## Estado y limitaciones conocidas

- Las pruebas cubren solo la construcción de la interfaz, no las reglas del juego.
- Los recursos de audio pesan unos 80 MB en `.wav`, lo que hace lento clonar el repositorio.

## Autores

SANTIAGO ROCHA DURÁN · MARÍA IRMA DÍAZ ROZO  
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)

Programación Orientada a Objetos (POOB - 2 LEC y POOB-201 LAB)  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios de Ingeniería de Software  
Ingeniería de Sistemas e Ingeniería Estadística  
Escuela Colombiana de Ingeniería Julio Garavito  
2024-2  

## Estadísticas del repositorio

![Tamaño del código](https://img.shields.io/github/languages/code-size/JuanGuayazanC/POOBvsZOMBIES-POOB?style=flat-square&label=tama%C3%B1o%20del%20c%C3%B3digo)

## Licencia

El código se distribuye bajo la licencia MIT. Ver [LICENSE](LICENSE).
