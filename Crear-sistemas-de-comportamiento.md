El primer paso es crear el objeto del tipo de sistema deseado.

    BehaviourTree tree = new BehaviourTree();

Después se crean los nodos del sistema. Para ello se deben usar los métodos del objeto creado anteriormente y no los constructores directamente. De esta forma el grafo creará las conexiones y variables internas necesarias para la ejecución.

Muchos de los métodos para crear nodos son genéricos, por lo que si una de las subclases tiene algún parámetro que no comparta con el resto, se debe inicializar con un método Set después del constructor. Para poder crear los nodos en una sola linea, los métodos que se usan para inicializar variables fuera del constructor devuelven el propio objeto.

_En este ejemplo, como `ActionBTNode` es un subtipo de `LeafNode` que añade una variable de tipo `Action`, esta debe añadirse con el método `SetAction`. Lo mismo ocurre con `PerceptionBTNode` y la variable de tipo `Perception`._

    LeafNode actionNode = tree.CreateLeafNode<ActionBTNode>("Action").SetAction(action);
    LeafNode perceptionNode = tree.CreateLeafNode<PerceptionBTNode>("Perception").SetPerception(perception);
    Composite sel = tree.CreateComposite<SelectorNode>("Sel", false, action, perception);

## Crear árboles de comportamiento

Para crear un objeto BehaviourTree:

    BehaviourTree tree = new BehaviourTree();

El tipo de nodo que maneja un árbol de comportamiento es `BTNode`.
Estos a su vez pueden ser de tres tipos, según el número de nodos hijos que pueden tener.

- Hoja (`LeafNode`): No pueden tener nodos hijos.    
- Decorador (`DecoratorNode`): Tienen un único hijo.    
- Compuestos (`CompositeNode`): Tienen varios hijos. Se añade un parámetro booleano al constructor para indicar si el orden es aleatorio.
    
Según el tipo del nodo que queramos crear, debemos pasar los nodos hijos correspondientes.
    
    // Nodos hoja
    var perceptionNode = tree.CreateLeafNode<PerceptionBTNode>("Action").SetPerception(perception);
    var actionNode = tree.CreateLeafNode<ActionBTNode>("Action").SetAction(action);

    // Nodos decoradores
    var inverter = tree.CreateDecorator<InverterNode>("Sel", child)
    var iterator = tree.CreateDecorator<IteratorNode>("Iter", child).SetIterations(5);

    // Nodos compuestos
    var selector = tree.CreateComposite<SelectorNode>("Sel", false, child1, child2)
    var sequencer = tree.CreateComposite<SequencerNode>("Seq", false, child1, child2)

## Crear una máquina de estados

Para crear un objeto `FSM`:

    FSM fsm = new FSM();

El tipo de nodo que maneja un árbol de comportamiento es `State`.

Para crear un estado de una máquina de estados:

    ActionState actionState = fsm.CreateState<ActionState>("Action").SetAction(action)    

A diferencia de los otros sistemas de la API, en las máquinas de estados debemos crear las conexiones de forma explicita. Las conexiones entre estados se implementan con la clase `Transition` y contienen una variable de la clase `Perception`. Para crear una transición en una FSM:

    Transition transition = fsm.CreateTranstion("Transition", perception)

## Sistemas de utilidad

Para crear un objeto `UtilitySystem`:

    UtilitySystem utilitySystem = new UtilitySystem(1.3f, 0f);

- El primer parámetro es la inercia del sistema (múltiplicador para calcular la utilidad de la acción actual). 
- El segundo es el umbral de utilidad (valor minimo de utilidad que debe tener una acción para ser seleccionada).

## Nodo Inicial

El nodo inicial tiene una función distinta según el tipo de sistema:
- Árboles de comportamiento: La raíz del árbol. No puede tener nodos padre.
- Máquinas de estados: El estado de entrada, que será ejecutado cuando se inicie la máquina de estados.
- Sistema de utilidad: El elemento que será seleccionado en caso de que la utilidad máxima no llegue al umbral mínimo.

El nodo inicial de un grafo es el primer nodo de la lista, por lo que si no se modifica expresamente será el primer nodo en crearse. En la mayoría de casos tendremos que definirlo:

    behaviourGraph.SetStartNode(Node node)
   