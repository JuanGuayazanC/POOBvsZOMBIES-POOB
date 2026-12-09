# 📌 POOBvsZOMBIES

> ⚠️ Estado: **En desarrollo**

Simulador inspirado en Plants vs Zombies cada uno con habilidades y características propias. El objetivo principal es administrar recursos y diseñar tácticas para defenderse o atacar según el modo de juego seleccionado. Explora estrategias entre jugadores y máquinas con nuevos tipos de plantas, zombies, modos de juego y lógica de puntajes.

---

## 👥 Autores

SANTIAGO ROCHA DURAN y MARIA IRMA DIAZ ROZO  
- [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)  

Programación Orientada a Objetos (ISIS POOB - 2 LEC y POOB-201 LAB)  
Decanatura Ingeniería de Sistemas → Centro de Estudios de Ingeniería de Software  
Ingeniería de Sistemas e Ingeniería Estadística  
Escuela Colombiana de Ingeniería Julio Garavito  
2024-2  

## 🧠 Índice

- 📌 [Nombre del Proyecto](#-poobvszombies)
- 🚀 [Características](#-características)
- ⚙️ [Tecnologías](#️-tecnologías)
- 📦 [Instalación](#-instalación-y-requisitos)
- ▶️ [Uso](#️-uso)
- 🧪 [Pruebas](#-pruebas)
- 📁 [Estructura del Proyecto](#-estructura-del-proyecto)
- 📌 [TODOs / Funcionalidades Futuras](#-todos--funcionalidades-futuras)
- 👥 [Autores](#-autores)
- 📄 [Licencia](#-licencia)

---

## 🚀 Características

- ✅ Tres modos de juego: PvP, PvM, MvM
- ✅ Plantas y zombies personalizados (ECIPlant y ECIZombie)
- ✅ Sistema de recursos: soles y cerebros
- ✅ Persistencia de partidas y sistema de puntajes
- ✅ Interfaz gráfica amigable y adaptable
- ✅ Ideal para fines educativos, desarrollo de lógica y estrategia

---

## ⚙️ Tecnologías

![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white) ![JUnit](https://img.shields.io/badge/JUnit-25A162?style=flat-square&logo=junit5&logoColor=white)

- Lenguaje: `Java`
- Herramientas: `BlueJ`, `JUnit`, `IntelliJ IDEA`
- Dependencias: JUnit 5, librerías estándar de Java

---

## 📦 Instalación y Requisitos

### Clonar el repositorio
```bash
git clone https://github.com/JuanGuayazanC/POOBvsZOMBIES-POOB.git
```

### Requisitos

* Java 8+
* BlueJ, Eclipse o IntelliJ IDEA 
* JUnit 5

### Instalación

1. Abrir el proyecto en BlueJ o importar como proyecto Java en Eclipse
2. Ejecutar las clases de la capa presentación o el simulador principal

---

## ▶️ Uso

```bash
# Desde la carpeta del proyecto
javac -encoding utf-8 -d bin src/domain/*.java src/presentation/*.java
java -cp bin presentation.Start
```

> [!TIP]
> También puedes ejecutar la clase `Start` desde tu IDE (IntelliJ IDEA, Eclipse o BlueJ).

> [!IMPORTANT]
> La carpeta `src/presentation/resources` contiene las imágenes y los sonidos del juego. Algunas clases las buscan desde la raíz del repositorio (`src/presentation/...`) y otras desde `src/` (`presentation/...`).

---

## ▶️ Uso

```bash
# Desde la carpeta del proyecto
javac src/presentation/Start.java
java src/presentation/Start
```

> \[!NOTE]
> Asegúrate de tener instalado **Java 17 o superior** para garantizar la compatibilidad.

> \[!TIP]
> Puedes ejecutar directamente la clase `Start` desde tu IDE favorito (ej. **IntelliJ IDEA**, **BlueJ**, **Eclipse**) sin necesidad de compilar manualmente.

> \[!IMPORTANT]
> La carpeta `resources` dentro de `presentation` debe mantenerse con su estructura, ya que contiene imágenes y sonidos necesarios para el juego.

> \[!WARNING]
> Si se cambian los nombres de las imágenes o audios, el juego podría no cargarlos correctamente y fallar al iniciar.

> \[!CAUTION]
> No modifiques los paquetes `domain` y `presentation` sin revisar las dependencias, ya que contienen la lógica principal y la interfaz gráfica.


---

## 🧪 Pruebas

Las pruebas están en `src/test/GameTest.java` y usan JUnit 5. Ejecútalas desde tu IDE.

---

## 📁 Estructura del Proyecto

```
POOBvsZOMBIES-POOB/
├── docs/
│   └── diseno/
│       └── POOBvsZOMBIES.asta     ← diagramas de clases (Astah)
├── src/
│   ├── domain/                    ← lógica del juego
│   ├── presentation/              ← interfaz gráfica
│   │   └── resources/             ← imágenes y sonidos
│   └── test/
│       └── GameTest.java
├── README.md
└── LICENSE
```

👉 [Diagrama de clases](./docs/diseno/POOBvsZOMBIES.asta)

La documentación Javadoc se genera con `javadoc -encoding utf-8 -d docs/javadoc src/domain/*.java src/presentation/*.java`.

---

## 📌 TODOs / Funcionalidades Futuras

* [ ] Añadir sonidos y animaciones
* [ ] Mejorar interfaz gráfica con controles dinámicos
* [ ] Integrar un sistema de dificultad progresiva

---

## 📄 Licencia

Este proyecto está licenciado bajo propósitos académicos y educativos. Puedes consultar el archivo [LICENSE](./LICENSE) para más información.

---

