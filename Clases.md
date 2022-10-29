# BT Nodes
Nodo base de los árboles de comportamiento. Implementan la interfaz IStatusHandler.
## LeafBTNode
Subtipo de BTNode sin nodos hijos.
### ActionBTNode
Ejecutan una acción.
### PerceptionBTNode 
Ejecutan una percepción y transforman el valor booleano a Status.
### SubgraphBTNode
Ejecutan una submáquina.
## DecoratorNode
Modifican el valor devuelto de un nodo hijo.
### SuccederNode
Si el valor devuelto es Failure, lo cambia por sucess.
### InverterNode
Si el valor devuelto es Sucess lo cambia por failure y viceversa.
### LoopUntilNode
Si el valor devuelto es distinto del valor deseado, devuelve running y reinicia el nodo hijo.
### IteratorNode
Si recibe un valor Sucess o Failure, devuelve running e incrementa el contador hasta el número de iteraciones definido.
## CompositeNodes
Ejecutan distintos nodos hijo (en paralelo o en serie) y devuelven su valor modificado.
### SequencerNode
Ejecuta los nodos en serie hasta que alguno devuelve Failure. Devuelve Success si todos los nodos han devuelto Sucess.
### SelectorNode
Ejecuta los nodos en serie hasta que alguno devuelve Sucess. Devuelve Failure si todos los nodos han devuelto Failure. 
## ParallelNode
Ejecuta los nodos en paralelo hasta
