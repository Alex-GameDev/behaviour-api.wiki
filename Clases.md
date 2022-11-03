## Interfaces

 |Nombre | Desc | Implementado en|
 :--- | :--- | :---
 `IStatusHandler` | Obliga a implementar una propiedad "Status" de tipo `Status` y métodos para ejecutarse a lo largo del tiempo (`Start`, `Update`, `Stop`) | `BehaviourGraph`,`BTNode`, `State`, `UtilitySelectableNode`
 `IActionHandler` | Obliga a implementar una propiedad de tipo `Action`. | `ActionBTNode`, `ActionState`, `UtilityAction`
 `IPerceptionHandler` | Obliga a implementar una propiedad de tipo `Perception`. | `PerceptionBTNode`, `Transition`
 `ISubgraphHandler` | Obliga a implementar una propiedad de tipo `BehaviourGraph` | `SubgraphBTNode`, `SubgraphState`, `UtilitySubgraph`
 `IUtilityHandler` | Obliga a implementar una propiedad "Utility" de tipo `float`. | `UtilityNode`

## BT Nodes
Nodo base de los árboles de comportamiento. Sólo tienen una conexión de entrada y las conexiones de salida dependen del tipo.

### LeafBTNode
Subtipo de BTNode sin nodos hijos.
 | | |
 :--- | :--- 
 `ActionBTNode` | Ejecuta una acción y devuelve su valor `Status`. 
 `PerceptionBTNode` | Comprueba una percepción y transforman el valor booleano devuelto a `Status`. 
 `SubgraphBTNode` | Ejecutan una submáquina y devuelve su valor `Status`. 

### DecoratorNode
Nodos con un solo nodo hijo que modifican su valor.

 | | |
 :--- | :--- 
 `SuccederNode` | Si el valor devuelto es Failure, lo cambia por Success. 
 `InverterNode` | Si el valor devuelto es Success lo cambia por Failure y viceversa. 
 `LoopUntilNode` | Si el valor devuelto es distinto del valor deseado, devuelve running y reinicia el nodo hijo.
 `Iterator` | Si recibe un valor Success o Failure, devuelve running e incrementa el contador hasta el número de iteraciones definido.

### CompositeNodes
Ejecutan distintos nodos hijo (en paralelo o en serie) y devuelven su valor modificado.

 | | |
 :--- | :--- 
 `SequencerNode` | Ejecuta los nodos en serie hasta que alguno devuelve Failure. Devuelve Success si todos los nodos han devuelto Success.
 `SelectorNode` | Ejecuta los nodos en serie hasta que alguno devuelve Success. Devuelve Failure si todos los nodos han devuelto Failure. 
 `ParallelNode` | Ejecuta los nodos en paralelo hasta que alguno devuelve el valor guardado en `parallelNode.TargetState`.

## States
Nodo base de las máquinas de estados. Pueden tener múltiples conexiones de entrada y de salida. En cada iteración comprueban las transiciones de salida antes de ejecutarse.

 | | |
 :--- | :--- 
 `ActionState` | Ejecuta una acción.
 `SubgraphState` | Ejecuta una submáquina.
 `ExitState` | Cambia el estado de la FSM que lo contiene al especificado en `exitState.returnedStatus`.

## Transitions
Conexiones de las máquinas de estados. Las transiciones contienen una percepción que comprueban en cada iteración y si se cumple cambian el estado actual de la FSM al nodo destino de la transición.

 | | |
 :--- | :--- 
 `Transition` | Comprueba una percepción y si se cumple cambia el estado de la FSM.
 `MealyTransition` | Hereda de `Transition` y añade un delegado de tipo `Action` que se ejecutará cuando se cumpla la percepción.

## UtilityNodes

Nodo base de los sistemas de utilidad. Implementan la interfaz IUtilityHandler.

### UtilitySelectableNodes

Nodos que pueden ser seleccionados y ejecutados por un sistema de utilidad. 

 | | |
 :--- | :--- 
 `UtilityAction` | Ejecuta una acción.
 `UtilitySubgraph` | Ejecuta una submáquina.
 `UtilityExitNode` | Cambia el estado del sistema de utilidad que lo contiene al especificado en `exitState.returnedStatus`.
 `UtilityBucket` | Elige entre varios elementos hijos según su utilidad y si la utilidad de este elemento es mayor al umbral definido en `bucket.bucketThreshold` se ejecutará aunque otros elementos que vayan después tengan más utilidad. 

### Factores

Permiten calcular la utilidad de los elementos en un sistema de utilidad. 

 | | |
 :--- | :--- 
 `Variablefactor` | Calcula la utilidad en base a un delegado de tipo `Func<float>`. Normaliza el valor devuelto por el delegado entre 0 y 1 usando sus valores `min` y `max`.
 `FunctionFactor` | Modifica el valor de un factor usando una función de utilidad (`UtilityFunction`). Las funciones de utilidad son clases que definen un método `Evaluate` que recibe un parámetro `float` y retornan otro `float`.
 `MinFusionFactor` | Devuelve el valor mínimo de utilidad de los Factores hijos.
 `MaxFusionFactor` | Devuelve el valor máximo de utilidad de los Factores hijos.
 `WeightedFusionFactor` | Devuelve la suma ponderada de utilidad de los Factores hijos. Los pesos se asignan en el array `factor.Weights`.





