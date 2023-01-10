## Resumen

API para la creación de sistemas de comportamiento.

## Módulos

La librería se compone de un módulo principal y distintos módulos independientes entre sí para implementar los distintos sistemas de comportamiento.
* Core - `behaviourAPI.Core`.
* Árboles de comportamiento - `behaviourAPI.BehaviourTrees`.
* Máquinas de estados - `behaviourAPI.StateMachines`.
* Sistemas de utilidad. - `behaviourAPI.UtilitySystems`.

## Cambios

### Sistemas de comportamiento
- Los sistemas de comportamiento funcionan como grafos formados por nodos.
- Los sistemas de comportamiento y los nodos mantienen un estado interno (Status).
- Los sistemas de comportamiento y los nodos tienen tres métodos de ejecución (Start, Update, Stop), para iniciarse, actualizarse y pararse respectivamente. El estado interno puede cambiar en estos métodos.
- Las partes de la API correspondientes a cada tipo de sistema son independientes entre sí y pueden usarse sin el resto.
- Posibilidad de crear nuevos tipos de nodos: Decoradores, composites, estados, factores, etc.
- Posibilidad de crear nuevos tipos de sistemas de comportamiento.
- Control de errores al crear los sistemas (evitar bucles o conexiones repetidas) y al ejecutarlos (entrar en un sistema que ya se está ejecutando, ejecutar un estado sin acción, un decorador sin nodo hijo, etc.).
- Sistema de eventos para comprobar cuando un nodo o sistema ha cambiado su estado interno.

### Acciones
- Las acciones se crean a partir de la clase "Action" y pueden tener métodos que se ejecutan al iniciar y parar los nodos que la contienen y un método que devuelve un valor "Status" al actualizarse.
- Posibilidad de crear nuevos tipos de acciones.
- Se incluyen un tipo de acción "EnterGraphAction" para contener un subsistema de comportamiento dentro de un nodo. Cuando se para la ejecución del nodo que tiene esta acción, el subsistema puede pararse también o conservar su estado de forma que si se vuelve a entrar al nodo, la ejecución no comience de nuevo.
- Se incluye un tipo de acción "ExitGraphAction" para finalizar la ejecución de un sistema con un valor Status concreto.

### Percepciones
- Se incluye un tipo de percepción "FinishExecutionPerception" que comprueba el valor Status de un nodo.
- Las percepciones de tipo And y Or permiten más de dos percepciones hijas.
- Se incluye una percepción de tipo "PushPerception" que se asigna a un elemento como una transición o un nodo hoja y lo activa de forma externa.

### FSM
- Máquina de estados de pila.
- Las transiciones de una FSM comprueban una percepción y pueden realizar una acción cuando se activan.
- Estados que pueden asignar probabilidad a sus transiciones.

### BT
- Los árboles de comportamiento siempre se ejecutan desde el nodo raíz a los nodos hoja, y el camino que sigue la ejecución depende del estado interno de los nodos.

### US
- Se pueden crear grupos de acciones con prioridad(Buckets). Los grupos pueden tener a la vez subgrupos.
- Los sistemas de utilidad y grupos de acciones tienen un umbral de utilidad. Si no se supera por ninguna acción, se ejecutará la acción por defecto, que  será la primera de la lista si no se cambia.
- Las acciones en los sistemas de utilidad pueden marcarse para que terminen la ejecución del sistema cuando se completan.



