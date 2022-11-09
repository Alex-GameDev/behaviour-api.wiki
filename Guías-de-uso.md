# Como funcionan los grafos de comportamiento

Son **grafos** formados por **nodos** y **conexiones** de distintos tipos, que permiten definir su funcionalidad. 

Los grafos de comportamiento tienen un "estado de ejecución" definido en la propiedad `Status`, que es un tipo enumerado. Puede tomar los sigueintes valores:

- `Status.None` : No está ejecutándose o la ejecución ha terminado con Stop().
- `Status.Running` : La ejecución está en proceso.
- `Status.Success` : La ejecución ha terminado con éxito.
- `Status.Failure` : La ejecución ha terminado con fallo.
- `Status.Error` : La ejecución ha tenido algún error.

Los grafos tienen tres métodos de ejecución:
 - `Start`: Se llama al principio de la ejecución. Pone su estado a `Status.Running`.
 - `Update`: Se llama cada iteración del bucle de ejecución. Pueden cambiar su estado a `Status.Success` o `Status.Failure`.
 - `Stop`: Se llama cuando termina la ejecución. Pone su estado a `Status.None`.

Los nodos de los grafos generalmente también tienen esta propiedad `Status` y los mismos métodos de ejecución, pudiendo afectar al estado del grafo. Este comportamiento común permite combinar distintos tipos de grafos entre sí.

# Crear grafos de comportamiento

El primer paso es crear el objeto del tipo de sistema deseado.

    BehaviourTree tree = new BehaviourTree();

Después se crean los nodos del grafo. Para ello se deben usar los métodos específicos del objeto creado anteriormente y no los constructores de los nodos directamente. De esta forma el grafo creará las conexiones y variables internas necesarias para la ejecución.

> (!) Muchos de los métodos para crear nodos son genéricos, por lo que si una de las subclases tiene algún parámetro que no comparta con el resto, se debe inicializar después de crearlo. Esto permite crear nuevos tipos de nodos sin tener que reimplementar los métodos para instanciarlos.<br><br>
Para poder crear e inicializar los nodos en una sola línea, los métodos (_setters_) que se usan para inicializar variables fuera del constructor devuelven el propio objeto. <br><br>
 _En este ejemplo, como `IteratorNode` es un subtipo de `DecoratorNode` que añade una variable de tipo int, esta puede definirse con el método `SetIterations` en una sola linea o usar directamente la variable publica `Iterations`._

    // En una sola linea
    IteratorNode iterator = tree.CreateDecoratorNode<IteratorNode>("Iter").SetIterations(5);
    // En varias lineas
    IteratorNode iterator = tree.CreateDecoratorNode<IteratorNode>("Iter");
    iterator.Iterations = 5;

> (!) Los nombres de los nodos deben ser únicos dentro de un mismo sistema, al igual que los nombres de las transiciones dentro de un FSM.

## Crear árboles de comportamiento

Para crear un objeto BehaviourTree:

    BehaviourTree tree = new BehaviourTree();

El tipo de nodo que maneja un árbol de comportamiento es `BTNode`.
Estos a su vez pueden ser de tres tipos, según el número de nodos hijos que pueden tener.

- Hoja (`LeafNode`): No pueden tener nodos hijos. Puede contener una acción o una percepción.   
- Decorador (`DecoratorNode`): Tienen un único hijo.    
- Compuestos (`CompositeNode`): Tienen varios hijos. Se añade un parámetro booleano al constructor para indicar si el orden es aleatorio.
    
Según el tipo del nodo que queramos crear, debemos pasar los nodos hijos correspondientes.
    
    // Nodos hoja
    var actionNode = tree.CreateActionBTNode("Action", action);
    var perceptionNode = tree.CreatePerceptionBTNode("Perception", perception);

    // Nodos decoradores
    var succeder = tree.CreateDecorator<SuccederNode>("suc", child);
    var inverter = tree.CreateDecorator<Inverter>("Inv", child);
    var iterator = tree.CreateDecorator<IteratorNode>("Iter", child).SetIterations(5);
    var loopuntil = tree.CreateDecorator<LoopUntil>("Iter", child).SetTargetValue(Success).SetMaxIterations(-1);
    var condition = tree.CreateDecorator<ConditionDecoratorNode>("cond", child).SetCondition(perception);

    // Nodos compuestos
    var selector = tree.CreateComposite<SelectorNode>("Sel", listOfChilds, false)
    var sequencer = tree.CreateComposite<SequencerNode>("Seq", listOfChilds, false)

## Crear una máquina de estados

Para crear un objeto `FSM`:

    FSM fsm = new FSM();

El tipo de nodo que maneja un árbol de comportamiento es `State`.

Para crear un estado de una máquina de estados debemos pasar un nombre y una acción:

    State State = fsm.CreateState("Action", action); 

A diferencia de los otros sistemas de la API, en las máquinas de estados debemos crear las conexiones de forma explicita. Las conexiones entre estados se implementan con la clase `Transition` y contienen una variable de la clase `Perception`. Para crear una transición en una FSM debemos definir un nombre, los estados origen y destino y la percepción que la activa.

    Transition transition = fsm.CreateTranstion<Transition>("Transition", stateFrom, stateTo, perception);
    Transition transition = fsm.CreateTranstion<MealyTransition>("Transition", stateFrom, stateTo, perception).SetOnPerformAction(() => ...);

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
    utilitySystem.CreateUtilityAction("action", factor, action);

    // Crear grupos de elementos de utilidad
    utilitySystem.CreateUtilityBucket("bucket", listOfElements, threshold, inertia, bucketThreshold);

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

## Entrar a un subgrafo

Un nodo acción puede entrar a un subgrafo si contiene una acción de tipo `EnterGraphAction`. Cuando se ejecute este nodo, se ejecutará el grafo que contiene. En el siguiente ejemplo un árbol de comportamiento contiene una FSM en uno de sus nodos, pero todos los grafos de comportamiento pueden tener como subgrafos cualquier otro, independientemente de la implementación, ya que todos se basan en los mismos métodos de ejecución (Start, Update, Stop). 

    BehaviourTree parent = new BehaviourTree();
    FSM subgraph = new FSM();
    EnterGraphAction subgraphAction = new EnterSubgraphAction(subgraph);
    ActionBTNode subgraphNode = parent.CreateActionBTNode("subgraph", subgraphAction);
 
## Salir de los subgrafos

La forma de salir de un grafo es **hacer que su ejecución termine, haciendo que su propiedad Status tenga un valor Success o Failure**. Para modificar este estado de un grafo se crean acciones de tipo `ExitGraphAction`. Siguiendo el ejemplo anterior, para salir de la FSM al BehaviourTree padre con un valor `Status == Success`:

    ExitGraphAction exitAction = new ExitGraphAction(child, Status.Success);
    State exitState = child.CreateState("exit", exitAction);

Cuando la FSM alcance el estado "exit", cambiará su estado a `Success`. El nodo del árbol que contiene la FSM también cambiará su estado a Success, continuando la ejecución.

> Los árboles de comportamiento también salen automáticamente al grafo padre al finalizar su ejecución, ya que cambian su estado al estado del nodo raíz.

> También se puede salir del subgrafo interrumpiendo la ejecución del nodo que lo contiene desde el grafo padre, por ejemplo si una máquina de estados ejecuta una transición desde el nodo que contiene la submáquina a otro nodo cualquiera o si un sistema de utilidad cambia el elemento seleccionado.

