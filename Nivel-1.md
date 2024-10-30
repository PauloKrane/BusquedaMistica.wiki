# Diseño de Nivel 1: Bosque Encantado 

## Mapa General

* ### Estilo Visual: 
Un bosque místico y ligeramente oscuro, con tonalidades verdes y marrones, niebla suave para dar un aspecto misterioso, y algunos efectos de luces que atraviesan las ramas de los árboles.
* ### Distribución: 
El bosque está dividido en varias secciones con árboles, arbustos, rocas, y caminos estrechos que guían al jugador a explorar distintas áreas.
* ### Amuleto: 
Se encuentra oculto bajo un árbol específico, pero está bloqueado por un acertijo que el jugador debe resolver para obtenerlo.

#  Elementos del Nivel

## Escenario Principal:

* ### Arbustos y Plantas: 
Añade arbustos de diferentes tamaños y colores para dar variedad al ambiente.
* ### Árboles Grandes: 
Algunos árboles son más grandes y actúan como barreras naturales que el jugador no puede atravesar.
* ### Puentes Rotundos:
Sirven como obstáculos; uno de los puentes tiene una parte destruida, y el jugador debe encontrar una forma alternativa para cruzarlo.
* ### Niebla Baja: 
Efecto visual para dar un aire de misterio y hacer que la visibilidad sea limitada en algunas áreas.
Enemigos

* ### Criaturas del Bosque:
Pequeñas criaturas (como conejos o duendes) que patrullan el bosque. Estas criaturas siguen patrones simples y pueden perseguir al jugador si se acercan demasiado.
* ### Trampas Ocultas: 
Trampas en forma de raíces o arbustos espinosos, que restan vida al jugador si las toca.
Pistas para el Acertijo

## Ubicación de las Pistas:
* ### Pista 1: 
Oculta detrás de un arbusto espeso cerca del inicio del nivel.
* ### Pista 2: 
Situada junto a una roca grande a la derecha del mapa, accesible tras cruzar un puente roto.
* ### Pista 3:
Cerca de un río pequeño en el lado izquierdo del mapa.
* ### Acertijo: 
Las pistas se refieren a símbolos antiguos grabados en árboles específicos del bosque. El jugador debe activar estos símbolos en un orden correcto para desbloquear el amuleto escondido bajo un árbol especial.

## Objetivo del Nivel
* ### Encuentra el Amuleto Mágico: 
El jugador debe reunir las tres pistas y resolver el acertijo relacionado con los símbolos grabados en ciertos árboles. Al activar los símbolos en el orden correcto, el amuleto se desbloquea.
* ### Desbloquear la Salida: 
Una vez que el jugador posee el amuleto, una puerta mística se abre en el lado opuesto del bosque, permitiéndole salir al siguiente nivel.

# Estructura del Nivel en Pygame

Elementos de Código Básicos
Creación del Mapa:

Puedes usar una matriz para representar las áreas transitables (0) y obstáculos (1) en el bosque.
Movimiento de Enemigos:

Configura un patrón de movimiento para las criaturas del bosque usando una IA sencilla que patrulle ciertas zonas y persiga al jugador cuando esté cerca.
Interacción con Pistas y Acertijo:

Programa la recolección de pistas, que luego pueden mostrarse en pantalla cuando el jugador las recoja.
Configura una función para "activar" los símbolos en el orden correcto.

Elementos Gráficos en Adobe Illustrator
Escenario de Fondo:

Diseña un fondo con árboles altos y vegetación densa en tonos verdes y marrones, y exporta en PNG para usarlo en el juego.
Amuleto:

Crea el amuleto con una apariencia brillante y detalles que lo hagan ver mágico. Puede ser un símbolo sencillo en tonos dorados.
Enemigos y Criaturas:

Diseña criaturas del bosque que no sean intimidantes pero que parezcan mágicas, como conejos con un brillo especial o pequeños duendes.
Pistas:

Crea íconos o textos en estilo antiguo para mostrar las pistas cuando el jugador las recoja.
Este diseño detalla el aspecto visual y la mecánica de "Bosque Encantado", proporcionando una experiencia completa y atractiva para el jugador en el primer nivel.






