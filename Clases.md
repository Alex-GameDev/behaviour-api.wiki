# BT Nodes
Nodo base de los árboles de comportamiento. Implementan la interfaz IStatusHandler.
## LeafBTNode
Subtipo de BTNode sin nodos hijos.

### ActionBTNode
Ejecutan una acción.
- **PerceptionBTNode**: Ejecutan una percepción y transforman el valor booleano a Status.
- **SubgraphBTNode**: Ejecutan una submáquina.
## 