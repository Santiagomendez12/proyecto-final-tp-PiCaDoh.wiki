## 2 Descripción de la propuesta

### 2.1 Descripción de Nuestra Propuesta:

**Pi-Ca-Doh!** es un videojuego de cartas por turnos donde dos jugadores se enfrentan en un duelo estratégico utilizando mazos personalizados. Inspirado en el clásico *Yu-Gi-Oh!*, pero con mecánicas y lore originales, el juego propone batallas dinámicas, una selección de cartas previa a cada partida y un universo narrativo único detrás de cada personaje.

Cada partida se juega de forma local entre dos computadoras conectadas por LAN. Antes del inicio del duelo, ambos jugadores eligen su mazo mediante una mecánica tipo *draft*, seleccionando entre pares de cartas propuestas de forma aleatoria. El mazo final de cada jugador contiene 22 cartas: 15 de tipo personaje y 7 de tipo efecto.

Durante el juego, cada jugador podrá invocar cartas al campo, activar efectos y atacar al rival o sus cartas, siguiendo una estructura de turnos y condiciones estratégicas. El campo de batalla cuenta con 5 casillas para personajes, 2 para efectos y 1 casilla central donde el propio sistema invocará una carta tipo campo cada cinco turnos, modificando el desarrollo de la partida con efectos globales.

Una de las mecánicas clave del juego es el sistema de progresión por turnos, donde las cartas tipo personaje están clasificadas por niveles. A medida que avanzan los turnos, se habilita la invocación de cartas de mayor nivel, mientras que algunas de menor nivel dejan de poder ser utilizadas, incentivando el uso estratégico y oportuno de las cartas. Esto agrega profundidad al juego, ya que elegir muchas cartas de nivel alto puede resultar riesgoso si no se alcanza el turno adecuado para invocarlas.

La progresión de turnos e invocación se estructura de la siguiente manera:

- **Turno 1:** Solo se pueden invocar cartas de nivel 1 y 2.  
- **Turno 2:** Solo se pueden invocar cartas de nivel 1 y 2.  
- **Turno 3:** Se habilitan las cartas de nivel 3 (niveles 1, 2 y 3 disponibles).  
- **Turno 4:** Se mantiene el acceso a niveles 1, 2 y 3 (condición estratégica).  
- **Turno 5:** Se habilita el nivel 4 (niveles 1, 2, 3 y 4 disponibles).  
- **Turno 6:** Solo se pueden invocar cartas de nivel 2, 3 y 4 (se inhabilita el nivel 1).  

(ETC. Teniendo en cuenta que son 22 cartas en total, con 15 personajes y 7 efectos, los cuales solo puedes invocar 1 de cada uno por turno, no se cree que superarán los 20 turnos por partida).

Esta escalabilidad obliga a planificar el mazo y las jugadas con precisión, evitando que cartas clave queden inutilizables por no haber sido invocadas en su ventana de oportunidad.

Además, el menú principal del juego ofrece una sección especial llamada “**LORE**”, donde los jugadores pueden explorar las historias de cada carta tipo personaje. Estas narraciones están interconectadas, formando un universo narrativo coherente que aporta identidad, profundidad e inmersión al mundo de *Pi-Ca-Doh!*.

El proyecto será desarrollado íntegramente en **Java**, aplicando los principios de la programación orientada a objetos, el uso de sockets para conexión en red y una interfaz visual intuitiva.

---

### 2.2 Tácticas de Trabajo

El desarrollo del videojuego *Pi-Ca-Doh!* se llevará a cabo mediante una planificación estructurada por etapas, aplicando metodologías de programación y organización de proyectos, enfocadas en garantizar un avance progresivo, funcional y testeado.

#### Fases del desarrollo

**Etapa de Diseño y Planificación**

- Definición de reglas del juego y estructura de turnos.  
- Diseño del campo de batalla y las zonas de invocación.  
- Clasificación de cartas por tipo y nivel.  
- Desarrollo del lore general y conexiones narrativas entre cartas.  
- Bocetado de interfaz gráfica y funcionalidades clave del menú.  

**Etapa de Programación Base**

- Implementación de clases base: Carta, Jugador, Campo, Mazo.  
- Sistema de turnos y lógica de juego.  
- Gestión de cartas invocadas, descartes y ataques.  
- Condiciones de victoria y control de puntos de vida.  

**Etapa de Conectividad entre Jugadores**

- Se está evaluando la implementación de un sistema de conexión en red entre dos computadoras.  
- Las opciones posibles incluyen: conectividad vía LAN local o conexión mediante IP (cliente-servidor).  
- Esta parte del desarrollo dependerá de las pruebas técnicas, recursos disponibles y viabilidad de implementación.  
- El objetivo es lograr una experiencia multijugador fluida en una red entre dos jugadores, aunque el método de conexión está aún en estudio.  

**Etapa de Interfaz Gráfica**

- Creación de menú principal con acceso a:  
  - Jugar partida  
  - Ver LORE  
  - Salir  
- Interfaz de partida: tablero, casillas, cartas, turnos y acciones.  
- Diseño visual de cartas e implementación de gráficos representativos.  

**Etapa de Narrativa**

- Desarrollo de las historias individuales de cada carta tipo personaje.  
- Estructuración del LORE para que las descripciones se conecten entre sí.  
- Programación de la sección "LORE" con galería de cartas e historia asociada.  

**Etapa de Testing y Ajustes**

- Pruebas funcionales del juego entre dos jugadores.  
- Revisión de errores y balance de cartas.  
- Ajustes visuales y de jugabilidad.  
- Feedback de usuarios en partidas de prueba.  

#### Organización y herramientas

- **Entorno de desarrollo:** Eclipse IDE (Java)  
- **Control de versiones:** Git (local o en repositorio privado)  
- **Recursos gráficos:** Software de edición de imágenes para cartas y campo  
- **Documentación del progreso:** Archivo compartido con avances, bugs y mejoras pendientes  

---

### 2.3 Apartado de diseño del juego (Game Design)

A continuación se presentan bocetos conceptuales e ideas visuales del diseño del videojuego *Pi-Ca-Doh!*, enfocados en la estructura del campo de batalla, el menú principal y la representación de las cartas.

#### Diseño del campo de batalla

El campo de juego se dividirá en zonas específicas:

- 5 casillas de invocación para cartas tipo personaje por jugador, ubicadas horizontalmente.  
- 2 casillas para cartas tipo efecto por jugador, posicionadas arriba o debajo de las de personaje.  
- 1 casilla central compartida, donde se invocará automáticamente una carta tipo campo cada 5 turnos, la cual afectará las condiciones del juego para ambos jugadores.

### Así es el campo de Yu-Gi-Oh! tradicional:

![img1](https://github.com/user-attachments/assets/ce59dea3-af30-47cf-a817-1ac6c9379287)

Nosotros pensamos darle nuestro estilo, pero nos basaremos en un campo así.

### Menú principal del juego

El menú principal contará con tres secciones clave:

- **Jugar partida:** Permite crear tu mazo, conectarte con otro jugador y comenzar la partida.

- **LORE:** Sección narrativa donde se podrá visualizar la descripción e historia conectada de cada carta tipo personaje.

- **Salir:** Opción para cerrar el juego.

---

### 🃏 Ejemplo de diseño de carta

Cada carta contará con los siguientes elementos visuales:

- Imagen central del personaje, efecto o campo.

- Nombre de la carta.

- Nivel (solo en cartas tipo personaje).

- Valores de ATK y DEF para las cartas tipo personaje.

- Iconos para representar el tipo (personaje, efecto, campo).

- Breve texto descriptivo o efecto (solo visible en la partida).

En el caso del **LORE**, una ventana emergente mostrará la historia completa del personaje.

(Aquí haremos una fusión entre diferentes tipos de cómo es la carta, con cartas como las de *Yu-Gi-Oh!*, *Magic: The Gathering*, *Hearthstone*). Cartas en las que nos basaremos, pero obviamente dándole originalidad y nuestro estilo.

![img2](https://github.com/user-attachments/assets/033531bb-ad35-4273-93bb-a1c94c859566)

![img3](https://github.com/user-attachments/assets/5380381d-f5d8-4c35-a105-887bcb567989)

![img4](https://github.com/user-attachments/assets/1c7accd2-8d15-46a0-b58d-af6d0d5163c4)

**Nota:** Los gráficos serán creados con herramientas de edición digital o a mano alzada y digitalizados, y se irán incorporando progresivamente a medida que avance el desarrollo visual del proyecto.
