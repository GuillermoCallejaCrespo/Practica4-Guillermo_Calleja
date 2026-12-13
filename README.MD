# Práctica 4 – Diseño de una experiencia de realidad virtual

**Autor:** Guillermo Calleja  
**Asignatura:** Dispositivos y Formatos  
**Grado:** Diseño de Videojuegos  
**Universidad:** Universidad de Burgos  
**Motor:** Unreal Engine 5  
**Tecnología:** Meta XR Plugin  

## 1. Introducción

El objetivo de esta práctica es desarrollar una mecánica de interacción en realidad virtual que permita a un usuario sin experiencia previa familiarizarse con el entorno virtual y superar el efecto novedad.

Para ello, se ha desarrollado un minijuego basado en la manipulación y el encaje de figuras geométricas, utilizando las funcionalidades de agarre y física aprendidas durante la práctica anterior.

## **Importante 
Para acceder al minijuego hay que acceder a la sala cubierta iluminada del escenario.**

## 2. Ficha de diseño de la mecánica

### Nombre de la mecánica

Encaja y aprende.

### Descripción

El jugador debe agarrar diferentes figuras geométricas y colocarlas en sus respectivos huecos. La experiencia se divide en dos zonas con una dificultad progresiva:

- **Primera zona:** el jugador dispone de tres figuras geométricas (un cubo, una esfera y un cono) que debe encajar atendiendo únicamente a su forma.
- **Segunda zona:** el jugador dispone de seis figuras distribuidas de manera más desordenada. En esta ocasión, debe identificar tanto la forma como el color correspondiente a cada figura.

Cada pieza tiene un único hueco válido.

### Acciones que enseña y orden de aprendizaje

| Orden | Acción | Objetivo de aprendizaje |
|---|---|---|
| 1 | Identificar las figuras | Familiarizarse con el entorno virtual. |
| 2 | Acercar la mano a una figura | Aprender a calcular distancias en realidad virtual. |
| 3 | Agarrar la figura | Aprender a utilizar el botón de agarre del mando. |
| 4 | Transportar y manipular la figura | Mejorar la coordinación y el control de los objetos. |
| 5 | Soltar la figura en su hueco | Aprender a colocar objetos con precisión. |
| 6 | Repetir el proceso con mayor dificultad | Consolidar las acciones aprendidas. |

### Comunicación sin instrucciones escritas

La mecánica está diseñada para que el jugador comprenda el objetivo sin necesidad de leer instrucciones.

La correspondencia entre las figuras y sus huecos permite identificar visualmente dónde debe colocarse cada objeto. En la segunda zona, los colores proporcionan información adicional sobre la posición correcta de cada pieza.

La distribución de los elementos y las ayudas luminosas orientan al jugador durante la experiencia.

### Recompensas y feedback

Cuando el jugador coloca correctamente una figura:

- La figura queda unida al hueco correspondiente.
- Se desactivan sus físicas para evitar que caiga.
- Se activa una luz verde durante tres segundos, indicando que la acción se ha realizado correctamente.

La recompensa consiste en el feedback visual inmediato y en la satisfacción de completar progresivamente el conjunto de figuras.

### Duración estimada

Entre 3 y 5 minutos, dependiendo de la experiencia previa del usuario con la realidad virtual y de su habilidad para manipular los objetos.

### Transición a la experiencia principal

El tutorial se considera completado cuando el jugador ha colocado correctamente las nueve figuras de las dos zonas.

Una vez completada la actividad, el usuario habrá practicado las acciones básicas necesarias para afrontar una experiencia de realidad virtual más compleja.

La transición a una experiencia principal se plantea como una posible integración posterior del prototipo.

## 3. Posibles puntos de bloqueo

| Problema | Solución o medida de diseño |
|---|---|
| El jugador no sabe qué debe hacer. | La correspondencia visual entre las figuras y sus huecos facilita la comprensión del objetivo. |
| El jugador no encuentra el botón de agarre. | Las figuras se encuentran en una posición accesible que favorece la exploración de los controles. |
| El jugador no identifica el hueco correcto. | Se activa una ayuda luminosa después de diez segundos desde el agarre de la figura. |
| El jugador suelta accidentalmente una figura. | La figura mantiene sus propiedades físicas y puede volver a agarrarse. |
| El jugador intenta encajar una figura en un hueco incorrecto. | La figura no queda fijada y el jugador puede volver a intentarlo. |
| El jugador se aleja de la zona de interacción. | Las mesas agrupan los elementos necesarios para facilitar la orientación. |

## 4. Sistema de ayudas

Cada figura dispone de un sistema de ayuda independiente.

Cuando el jugador agarra una figura, comienza una espera de diez segundos. Si transcurrido ese tiempo la figura todavía no se ha encajado correctamente, su hueco correspondiente comienza a parpadear.

La luz de ayuda alterna entre un estado encendido y otro apagado cada 0,5 segundos.

Una vez que la figura se coloca correctamente, el sistema de ayuda deja de repetirse.

De esta manera, se proporciona asistencia al jugador sin mostrar simultáneamente ayudas de figuras con las que todavía no ha interactuado.

## 5. Tabla de controles

| Acción | Control del mando VR |
|---|---|
| Agarrar una figura | Man

## 5. Implementación técnica
La mecánica se ha desarrollado mediante Blueprints en Unreal Engine 5.

Las principales funcionalidades implementadas son:

- Agarre de objetos mediante BP_GrabComponent.
- Simulación de físicas en las figuras geométricas.
- Detección de solapamientos mediante Box Collision.
- Comprobación del hueco correspondiente mediante Is Overlapping Actor.
- Detección del momento en el que el jugador suelta una figura mediante On Dropped.
- Unión de las figuras mediante Attach Actor To Component.
- Feedback visual mediante Point Lights.
- Activación de ayudas mediante el evento On Grabbed.
- Control individual del estado de cada hueco mediante la variable booleana bEncajado.

Cada figura dispone de una referencia a su hueco correspondiente, lo que permite controlar de manera independiente el encaje, las recompensas y las ayudas.

## 6. Confort en realidad virtual

Para favorecer la comodidad del usuario durante sus primeros minutos en realidad virtual, se han tenido en cuenta las siguientes medidas:

- Ausencia de movimientos forzados de cámara.
- Interacciones realizadas mediante movimientos naturales de las manos.
- Objetos colocados sobre mesas para facilitar su manipulación.
- Ausencia de instrucciones escritas próximas al campo de visión.
- Aprendizaje progresivo de las interacciones.
- Ausencia de límites de tiempo que penalicen al jugador.


## 7. Mejoras implementadas

- Incorporación de dos zonas con dificultad progresiva.
- Identificación de las figuras mediante formas y colores.
- Feedback visual inmediato al realizar una acción correcta.
- Sistema de ayudas individualizado para cada figura.
- Activación automática de las ayudas tras diez segundos.
- Desactivación de las ayudas cuando se completa el encaje.
- Diseño intuitivo sin necesidad de instrucciones escritas.
