## Resumen

La librería se compone de un módulo principal o core y distintos módulos independientes entre sí para implementar los distintos sistemas de comportamiento.
* Core - `behaviourAPI.Core`.
* Árboles de comportamiento - `behaviourAPI.BehaviourTrees`.
* Máquinas de estados - `behaviourAPI.StateMachines`.
* Sistemas de utilidad. - `behaviourAPI.UtilitySystems`.

## Como construir sistemas de comportamiento.

El primer paso es crear el objeto del tipo de sistema deseado.

    BehaviourTree tree = new BehaviourTree();

Después se crean los nodos del sistema. Para ello se deben usar los métodos del objeto creado anteriormente y no los constructores directamente. De esta forma el grafo creará las conexiones y variables internas necesarias para la ejecución.

Muchos de los métodos para crear nodos son genéricos, por lo que si una de las subclases tiene algún parámetro que no comparta con el resto, se debe inicializar con un método Set después del constructor. Para poder crear los nodos en una sola linea, los métodos que se usan para inicializar variables fuera del constructor devuelven el propio objeto.

_En este ejemplo, como `ActionBTNode` es un subtipo de `LeafNode` que añade una variable de tipo `Action`, esta debe añadirse con el método `SetAction`. Lo mismo ocurre con `PerceptionBTNode` y la variable de tipo `Perception`._

    LeafNode action = tree.CreateLeafNode<ActionBTNode>("Action").SetAction(() => Status.Sucess);
    LeafNode perception = tree.CreateLeafNode<PerceptionBTNode>("Perception").SetPerception(() => true);
    Composite sel = tree.CreateComposite<SelectorNode>("Sel", false, action, perception);



   