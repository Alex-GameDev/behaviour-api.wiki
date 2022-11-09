# Diagramas de clases
## Core

```mermaid
classDiagram

class Node
class GraphElement
class Connection
class BehaviourGraph
class Status

class Perception
class CompoundPerception
class Action

class IActionHandler
class IPerceptionHandler
class IStatusHandler

<<Abstract>> Node
<<Abstract>> GraphElement
<<Abstract>> Connection
<<Abstract>> BehaviourGraph
<<Enumeration>> Status
<<Interface>> IActionHandler
<<Interface>> IPerceptionHandler
<<Interface>> IStatusHandler
<<Abstract>> Perception
<<Abstract>> CompoundPerception
<<Abstract>> Action

Node --|> GraphElement
GraphElement <|-- Connection
Node o--* Connection
BehaviourGraph ..|> IStatusHandler
Node --* BehaviourGraph
Connection --* BehaviourGraph
IStatusHandler --> Status
ISubgraphHandler --> BehaviourGraph
IActionHandler --> Action
Action --> Status
Action <|-- EnterGraphAction
Action <|-- ExitGraphAction
IPerceptionHandler --> Perception
Perception <|-- ConditionPerception
Perception <|-- CompoundPerception
CompoundPerception <|-- AndPerception
CompoundPerception <|-- OrPerception
Perception <|-- TimerPerception
Perception <|-- FinishExecutionPerception
FinishExecutionPerception --> IStatusHandler
Action <|-- FunctionalAction
```

### Interfaces

 |Nombre | Desc |
 :--- | :---
 `IStatusHandler` | Obliga a implementar una propiedad "Status" de tipo `Status` y métodos para ejecutarse a lo largo del tiempo (`Start`, `Update`, `Stop`) 
 `IActionHandler` | Obliga a implementar una propiedad de tipo `Action`.
 `IPerceptionHandler` | Obliga a implementar una propiedad de tipo `Perception`.

### Enums
|Nombre | Desc |
 :--- | :---
`Status` | Representa el estado de ejecución de un nodo o grafo. Sus valores son `None`, `Running`, `Success`, `Failure` y `Error`.

### Clases
|Nombre | Desc |
 :--- | :---
 `BehaviourGraph` | Clase base de los grafos de comportamiento. Contiene la lista de nodos y conexiones.
 `GraphElement` | Clase base de todos los elementos de un grafo.
 `Node` | Clase base de todos los nodos. Tiene conexiones de entrada y de salida.
 `Connection` | Clase base de todas las conexiones. Tiene un nodo inicial y un nodo final.
 `Action` | Clase base para las acciones. Representa una acción que puede realizar un agente.
 `FunctionalAction` | Acción que consiste en ejecutar un delegado de tipo Func\<Status\>.
 `EnterGraphAction` | Acción que ejecuta un grafo.
 `ExitGraphAction` | Acción que finaliza la ejecución de un grafo con un valor `Status` dado.
 `Perception` | Clase base para las percepciones. Representa una percepción que puede realizar un agente.
 `ConditionPerception` | Percepción que consiste en ejecutar un delegado de tipo Func\<bool\>.
 `FinishExecutionPerception` | Percepción que comprueba cuando un elemento ha terminado su ejecución, leyendo el valor `Status` de un elemento. Puede activarse cuando `Status == Success`, cuando `Status == Failure` o ambas. Puede usarse para crear transiciones en una FSM que se ejecuten cuando el estado origen termine su ejecución, para salir de subgrafos, etc.
 `CompoundPerception` | Percepción compuesta por varias percepciones. Devuelve false si no tiene percepciones.
 `AndPerception` | Percepcion compuesta que devuelve true solo si todas sus percepciones devuelven true.
 `OrPerception` | Percepcion compuesta que devuelve true si alguna de sus percepciones devuelve true.

## Behaviour Trees

```mermaid
classDiagram
class BehaviourGraph
class Node
class Connection

class IStatusHandler
class IActionHandler
class IPerceptionHandler

class BTNode
class LeafNode
class CompositeNode
class DecoratorNode

class SerialCompositeNode

<<Abstract>> BehaviourGraph
<<Abstract>> Node
<<Abstract>> Connection

<<Interface>> IStatusHandler
<<Interface>> IActionHandler
<<Interface>> IPerceptionHandler


<<Abstract>> BTNode
<<Abstract>> LeafNode
<<Abstract>> CompositeNode
<<Abstract>> DecoratorNode

<<Abstract>> SerialCompositeNode

Node <|-- BTNode
BehaviourGraph <|-- BehaviourTree
IStatusHandler <|.. BTNode
BTNode --* BehaviourTree
BTNode <|-- DecoratorNode
BTNode <|-- CompositeNode
BTNode <|-- LeafNode

LeafNode <|-- ActionBTNode
LeafNode <|-- PerceptionBTNode
ActionBTNode ..|> IActionHandler
PerceptionBTNode ..|> IPerceptionHandler

DecoratorNode <|-- ConditionDecoratorNode
DecoratorNode <|-- InverterNode
DecoratorNode <|-- SuccederNode
DecoratorNode <|-- LoopUntilNode
DecoratorNode <|-- IteratorNode

ConditionDecoratorNode ..|> IPerceptionHandler

CompositeNode <|-- ParallelCompositeNode
CompositeNode <|-- SerialCompositeNode
SerialCompositeNode <|-- SequencerNode
SerialCompositeNode <|-- SelectorNode

DecoratorNode o-- BTNode
CompositeNode o-- BTNode
BTConnection --|> Connection
BehaviourTree --> BTConnection
```
### Clases

 | Nombre | Desc |
 :--- | :--- 
 `BehaviourTree `| Tipo de grafo que recorre un camino desde la raíz en cada iteración. Este camino dependerá de los propios nodos. La ejecución termina cuando el nodo raíz devuelva un valor `Status` distinto a `Running`.
`BTNode `| Clase base de los nodos de un `BehaviourTree`. Solo tiene un nodo padre y el número de nodos hijos depende del tipo.
`BTConnection` | Clase base de las conexiones de un `BehaviourTree`. Es igual que una conexión normal pero se usa por seguridad (no poder usar conexiones de otros tipos como Transiciones en árboles de comportamiento) y para poder crear subtipos de conexiones si es necesario. 
`LeafBTNode` | Tipo de nodo que no tiene nodos hijos.
 `ActionBTNode` | Tipo de nodo hoja que ejecuta una acción y devuelve su valor `Status`. 
 `PerceptionBTNode` | Tipo de nodo hoja que ejecuta comprueba una percepción y transforman el valor booleano devuelto a `Status`. 
`DecoratorNode `| Tipo de nodo que tiene un único nodo hijo y devuelve su estado modificado.
 `SuccederNode` | Tipo de nodo decorador en el que si el valor devuelto es Failure, lo cambia por Success. 
 `InverterNode` | Tipo de nodo decorador en el que si el valor devuelto es Success lo cambia por Failure y viceversa. 
`ConditionalNode` | Tipo de nodo decorador que comprueba una condición (`Percepción`) y si se cumple, ejecuta el nodo hijo y devuelve su valor. Si no se cumple devuelve `Running`. Cada vez que la condición pasa de falso a verdadero inicia el nodo, y cuando pasa de verdadero a falso lo para.
 `LoopUntilNode` | Tipo de nodo decorador en el que si el valor devuelto es distinto del valor deseado, devuelve `Running` y reinicia el nodo hijo hasta un número máximo de iteraciones. Por defecto el valor deseado es `Success` y el número de iteraciones máximo es infinito (-1).
 `Iterator` | Si recibe un valor `Success` o `Failure`, devuelve `Running` e incrementa el contador hasta el número de iteraciones definido.
`CompositeNode` | Tipo de nodo con varios nodos hijos. Puede ejecutar sus hijos en el mismo orden siempre o en un orden aleatorio cada vez.
`SerialCompositeNode` | Tipo de nodo compuesto que solo ejecuta uno de sus nodos hijos en cada iteración.
`SequencerNode` | Tipo de nodo compuesto que ejecuta sus hijos uno a uno hasta que alguno devuelve `Failure`. Sólo devuelve `Success` si todos devuelven Success.
`SelectorNode` | Tipo de nodo compuesto que ejecuta sus hijos uno a uno hasta que alguno devuelve `Success`. Sólo devuelve `Failure` si todos devuelven `Failure`.
`ParallelCompositeNode` | Tipo de nodo compuesto que ejecuta todos los nodos hijos en cada iteración. Cuando uno de los hijos devuelve el valor objetivo (por defecto `Success`) detiene todas las ejecuciones de los hijos y devuelve ese valor. Si todas han terminado con el valor opuesto (por defecto `Failure`), devuelve `Failure`. Si no, devuelve `Running`.

## State Machines

```mermaid
classDiagram

class Node
class Connection
class BehaviourGraph
class IStatusHandler
class IPerceptionHandler
class IActionHandler

<<Abstract>> Node
<<Abstract>> Connection
<<Abstract>> BehaviourGraph
<<Interface>> IStatusHandler
<<Interface>> IPerceptionHandler
<<Interface>> IActionHandler

BehaviourGraph <|-- FSM
Node <|-- State
IActionHandler <|.. State
IStatusHandler <|.. State
State --* FSM
State *--* Transition
FSM <|-- StackFSM
Connection <|-- Transition
Transition <|-- MealyTransition
IPerceptionHandler <|.. Transition
```

### Clases

 | Nombre | Desc |
 :--- | :--- 
 `FSM`| Tipo de grafo que representa una máquina de estados. En cada iteración se ejecuta el nodo actual y se comprueban sus transiciones para cambiar de estado. 
 `StackFSM` | Subtipo de FSM que permite volver al estado anterior en una transición, almacenando los estados visitados en una pila. 
 `State` | Nodo base de las máquinas de estados. Puede tener muchas conexiones de entrada y de salida. Ejecuta una acción.
 `Transition` | Tipo de conexión en una máquina de estados. Comprueba una percepción y si se cumple cambia el estado de la FSM.
 `MealyTransition` | Hereda de `Transition` y añade un delegado de tipo `Action` que se ejecutará cuando se cumpla la percepción.

## UtilitySystems

```mermaid

classDiagram
class BehaviourGraph
class Node
class Connection

class IStatusHandler
class IActionHandler

class IUtilityHandler
class UtilityNode
class UtilitySelectableNode
class Factor
class FusionFactor
class UtilityFunction

<<Abstract>> BehaviourGraph
<<Abstract>> Node
<<Abstract>> Connection

<<Interface>> IStatusHandler
<<Interface>> IActionHandler

<<Interface>> IUtilityHandler
<<Abstract>> UtilityNode
<<Abstract>> UtilitySelectableNode
<<Abstract>> Factor
<<Abstract>> FusionFactor
<<Abstract>> UtilityFunction

Node <|-- UtilityNode
Connection <|-- UtilityConnection
 UtilitySystem --> UtilityConnection
BehaviourGraph <|-- UtilitySystem
IUtilityHandler <|.. UtilityNode
UtilityNode <|-- UtilitySelectableNode
IStatusHandler <|.. UtilitySelectableNode

UtilitySelectableNode <|-- UtilityBucket
UtilityBucket *-- UtilitySelectableNode

UtilitySelectableNode <|-- UtilityAction
UtilitySelectableNode --* UtilitySystem
UtilityAction *-- Factor

UtilityAction ..|> IActionHandler
UtilityNode <|-- Factor

Factor <|-- VariableFactor
Factor <|-- FusionFactor
Factor <|-- FunctionFactor
FusionFactor <|-- MaxFusionFactor
FusionFactor <|-- MinFusionFactor
FusionFactor <|-- WeightedFusionFactor
UtilityFunction <|-- CustomFunction
UtilityFunction <|-- LinearFunction
UtilityFunction <|-- PointedFunction

FunctionFactor o-- UtilityFunction

Factor --* FusionFactor
Factor --o FunctionFactor

```
### Interfaces
 |Nombre | Desc |
 :--- | :---
 `IUtilityHandler` | Obliga a implementar una propiedad "Utility" de tipo `float`. 

### Clases

|Nombre | Desc |
 :--- | :---
`UtilitySystem` | Tipo de grafo que selecciona un elemento de una lista según su valor de utilidad.
`UtilityNode` | Nodo base de los sistemas de utilidad.
`UtilityConnection` |
`UtilitySelectableNode` | Nodo que pueden ser seleccionados y ejecutados por un sistema de utilidad. 
`UtilityAction` | Nodo que calcula su utilidad con un `Factor` y ejecuta una acción.
 `UtilityBucket` | Elige entre varios elementos hijos según su utilidad y si la utilidad de este elemento es mayor al umbral definido en `bucket.bucketThreshold` se ejecutará aunque otros elementos que vayan después tengan más utilidad. 
 `Factor` | Permiten calcular la utilidad de los elementos en un sistema de utilidad. 
 `Variablefactor` | Calcula la utilidad en base a un delegado de tipo `Func<float>`. Normaliza el valor devuelto por el delegado entre 0 y 1 usando sus valores `min` y `max`.
 `FunctionFactor` | Modifica el valor de un factor usando una función de utilidad (`UtilityFunction`). Las funciones de utilidad son clases que definen un método `Evaluate` que recibe un parámetro `float` y retornan otro `float`.
`UtilityFunction` | Clase con un método "Evaluate" que transforma un valor de utilidad (x) en otro (y).
`CustomFunction` | El método "evaluate" ejecuta un delegado de tipo Func\<float,float\>
`LinearFunction` | La función que cambia el valor de utilidad es una función linear (y = mx + n). Los parámetros m y n se pasan al constructor.
`PointedFunction` | La función es una linea a trozos.
`FusionFactor` | Factor que calcula su valor de utilidad en base a varios factores.
 `MinFusionFactor` | Devuelve el valor mínimo de utilidad de los Factores hijos.
 `MaxFusionFactor` | Devuelve el valor máximo de utilidad de los Factores hijos.
 `WeightedFusionFactor` | Devuelve la suma ponderada de utilidad de los Factores hijos. Los pesos se asignan en el array `factor.Weights`.