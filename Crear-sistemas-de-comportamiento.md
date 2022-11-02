El primer paso es crear el objeto del tipo de sistema deseado.

    BehaviourTree tree = new BehaviourTree();

Después se crean los nodos del sistema. Para ello se deben usar los métodos del objeto creado anteriormente y no los constructores directamente. De esta forma el grafo creará las conexiones y variables internas necesarias para la ejecución.

> (!) Muchos de los métodos para crear nodos son genéricos, por lo que si una de las subclases tiene algún parámetro que no comparta con el resto, se debe inicializar con un método Set después del constructor. Para poder crear los nodos en una sola linea, los métodos que se usan para inicializar variables fuera del constructor devuelven el propio objeto. Esto permite crear nuevos tipos de nodos y no tener que reimplementar los métodos para instanciarlos.
> _En este ejemplo, como `ActionBTNode` es un subtipo de `LeafNode` que añade una variable de tipo `Action`, esta debe añadirse con el método `SetAction`. Lo mismo ocurre con `PerceptionBTNode` y la variable de tipo `Perception`._

    LeafNode actionNode = tree.CreateLeafNode<ActionBTNode>("Action").SetAction(action);
    LeafNode perceptionNode = tree.CreateLeafNode<PerceptionBTNode>("Perception").SetPerception(perception);
    Composite sel = tree.CreateComposite<SelectorNode>("Sel", false, action, perception);

> (!) Los nombres de los nodos deben ser únicos dentro de un mismo sistema, al igual que los nombres de las transiciones dentro de un FSM.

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
    var selector = tree.CreateComposite<SelectorNode>("Sel", listOfChilds, false)
    var sequencer = tree.CreateComposite<SequencerNode>("Seq", listOfChilds, false)

## Crear una máquina de estados

Para crear un objeto `FSM`:

    FSM fsm = new FSM();

El tipo de nodo que maneja un árbol de comportamiento es `State`.

Para crear un estado de una máquina de estados:

    ActionState actionState = fsm.CreateState<ActionState>("Action").SetAction(action)    

A diferencia de los otros sistemas de la API, en las máquinas de estados debemos crear las conexiones de forma explicita. Las conexiones entre estados se implementan con la clase `Transition` y contienen una variable de la clase `Perception`. Para crear una transición en una FSM debemos definir un nombre, los estados origen y destino y la percepción que la activa.

    Transition transition = fsm.CreateTranstion("Transition", stateFrom, stateTo, perception);

## Sistemas de utilidad

Para crear un objeto `UtilitySystem`:

    UtilitySystem utilitySystem = new UtilitySystem(1.3f, 0f);

- El primer parámetro es la inercia del sistema (multiplicador que se aplica a la utilidad del elemento actual). 
- El segundo es el umbral de utilidad (valor mínimo de utilidad que debe tener un elemento para ser seleccionado).

La clase base de los nodos en los sistemas de utilidad es `UtilityNode`, y contienen un valor de utilidad (float entre 0 y 1). Estos nodos se dividen en dos tipos:
- Nodos elegibles (`UtilitySelectableNode`): Son nodos que puede seleccionar un sistema de utilidad para ejecutarlos.
- Factores (`Factor`): Sirven para definir la utilidad de los nodos.

Para crear nodos elegibles, los sistemas de utilidad tienen varios métodos dependiendo del tipo:

    // Crear elementos de utilidad
    utilitySystem.CreateUtilityElement<UtilityAction>("action", factor).SetAction(action);

    // Crear grupos de elementos de utilidad
    utilitySystem.CreateUtilityBucket<UtilityBucket>("bucket", listOfElements, threshold, inertia, bucketThreshold);

Lo mismo ocurre con los nodos de tipo factor:

    // Factores hoja
    utilitySystem.CreateVariableFactor("name", () => floatVariable, min, max);

    // Factores función
    utilitySystem.CreateFunctionFactor("name", factorChild, utilityCurve);

    // Factores fusión
    utilitySystem.CreateFusionFactor<MinFusionFactor>("name", listOfChilds);
    utilitySystem.CreateFusionFactor<MaxFusionFactor>("name", listOfChilds);
    utilitySystem.CreateFusionFactor<WeightedFusionFactor>("name", listOfChilds).SetWeigths(listOfWeights);


## Nodo Inicial

El nodo inicial tiene una función distinta según el tipo de sistema:
- Árboles de comportamiento: La raíz del árbol. No puede tener nodos padre.
- Máquinas de estados: El estado de entrada, que será ejecutado cuando se inicie la máquina de estados.
- Sistema de utilidad: El elemento que será seleccionado en caso de que la utilidad máxima no llegue al umbral mínimo.

El nodo inicial de un grafo es el primer nodo de la lista, por lo que si no se modifica expresamente será el primer nodo en crearse. En la mayoría de casos tendremos que definirlo:

    behaviourGraph.SetStartNode(Node node)

## Crear subgrafos

Todos los grafos de comportamiento pueden tener como subgrafos cualquier otro, independientemente de la implementación. Para ello cada grafo tiene un tipo de nodo subgrafo concreto:

- Árboles de comportamiento: `SubgraphBTNode` (subtipo de `LeafBTNode`).
- Máquinas de estados: `SubgraphState` (subtipo de `State`).
- Sistemas de utilidad: `SubgraphUtilityElement` (subtipo de `UtilityElement`).

Para crear estos subgrafos, se crea el tipo de nodo correspondiente y se pasa el subgrafo al método SetSubgraph.

    SubgraphBTNode subgraph = tree.CreateLeafNode<SubgraphBTNode>("subgraph").SetSubgraph(subgraph);
    SubgraphState subgraph = state.CreateState<SubgraphState>("subgraph").SetSubgraph(subgraph);
    SubgraphUtilityElement subgraph = utilitySystem.CreateUtilityElement<SubgraphUtilityElement>("subgraph", factor).SetSubgraph(subgraph);

## Salir de los subgrafos

La forma de salir de un grafo es **hacer que su ejecución termine, haciendo que su propiedad Status tenga un valor Success o Failure**, lo que indicará que la ejecución a terminado con éxito o fallo. Para modificar este valor se deben crear "nodos de salida".

> Los árboles de comportamiento también salen automáticamente al grafo padre al finalizar su ejecución.

> Si el grafo principal intenta salir, lo que ocurrirá es que se reiniciará al no tener grafo padre.

Para crear nodos de salida se usan los siguientes métodos, añadiendo el método SetStatus para decidir el valor del estado del grafo al salir.

    tree.CreateLeafNode<ExitBTNode>("exit").SetExitStatus(Status.Sucess);
    fsm.CreateState<ExitState>("exit").SetExitStatus(Status.Sucess);
    utilitySystem.CreateUtilityElement<ExitUtilityElement>("exit", factor).SetExitStatus(Status.Sucess);

> También se puede salir del subgrafo interrumpiendo la ejecución del nodo que lo contiene desde el grafo padre, por ejemplo si una máquina de estados ejecuta una transición desde el nodo que contiene la submáquina a otro nodo cualquiera o si un sistema de utilidad cambia el elemento seleccionado.



