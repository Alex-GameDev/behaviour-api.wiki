# Como funcionan los grafos de comportamiento

Los sistemas de comportamiento de la api están definidos como **Grafos dirigidos**. Los nodos de estos grafos son los que definen el funcionamiento del sistema.

Los nodos guardan sus conexiones con una lista de nodos **padres** y una lista de nodos **hijos**. 

Los grafos de comportamiento tienen un "estado de ejecución" definido en la propiedad `Status`, que es un tipo enumerado que toma los siguientes valores:

|||
 :--- | :---
`None` | No está ejecutándose.
`Running` | La ejecución está en proceso.
`Success` | La ejecución ha terminado con éxito.
`Failure` | La ejecución ha terminado con fallo.

Al ejecutar un sistema de comportamiento, el flujo de ejecución es controlado por el propio grafo y sus nodos. Este flujo de ejecución puede entrar, actualizar o salir de un nodo o grafo usando los **métodos de ejecución**. 

|||
 :--- | :---
`Start`| Se llama cuando la ejecución entra en el elemento.<br> Pone su estado a `Running`.
`Update`| Se llama cada iteración del bucle de ejecución. <br>Pueden cambiar su estado a `Success` o `Failure`.
`Stop`| Se llama cuando la ejecución sale del elemento.<br> Pone su estado a `None`.

<br><br>


# Crear grafos de comportamiento

Para crear un sistema de comportamiento, el primer paso es crear el objeto del tipo de sistema deseado.

    BehaviourTree tree = new BehaviourTree();

Después, se crean los nodos usando los métodos del objeto creado. De esta forma el grafo creará las conexiones y variables internas necesarias para la ejecución. 
Los nodos tienen un **nombre** asignado que se usa para buscarlo dentro del grafo. Al crear un nuevo nodo, se puede especificar el nombre o dejar que el sistema genere un nombre aleatorio.

    var actionNode = tree.CreateActionBTNode("Nodo acción", action); // El nombre del nodo es "Nodo acción"
    var actionNode = tree.CreateActionBTNode(action); // El nombre del nodo es generado por el sistema.          

>  Los nombres de los nodos deben ser únicos dentro de un mismo grafo.

Si un nodo tiene alguna propiedad específica, se puede dar valor usando los metodos _setters_. o usando la propiedad directamente.

    - En una sola linea, usando setter.
    IteratorNode iterator = tree.CreateDecoratorNode<IteratorNode>(child).SetIterations(5);
    - En varias lineas, usando la propiedad.
    IteratorNode iterator = tree.CreateDecoratorNode<IteratorNode>(child);
    iterator.Iterations = 5;

<br>

## Crear árboles de comportamiento

Para crear un `BehaviourTree`:

    BehaviourTree tree = new BehaviourTree();

El tipo de nodo que maneja un árbol de comportamiento es `BTNode`.
Estos a su vez pueden ser de tres tipos, según el número de nodos hijos que pueden tener.

|||
 :--- | :---
Hoja (`LeafNode`)| No pueden tener nodos hijos. Puede contener una acción o una percepción.   
Decorador (`DecoratorNode`)| Tienen un único hijo.    
Compuestos (`CompositeNode`)| Tienen varios hijos. Se añade un parámetro booleano al constructor para indicar si el orden de ejecución es aleatorio.
    
Según el tipo del nodo que queramos crear, debemos pasar los nodos hijos correspondientes en el método para crearlo.

### Crear nodos hoja
    
Se pasa como parámetro la acción que ejecuta el nodo.

    var actionNode = tree.CreateLeafNode(action);

### Crear nodo decorador

Se pasa como parámetro el nodo hijo del decorador. Los parámetros de cada tipo de decorador se pasan después.

    var succeder = tree.CreateDecorator<SuccederNode>(child);
    var loopuntil = tree.CreateDecorator<LoopUntil>(child).SetTargetValue(Success).SetMaxIterations(-1);
    var condition = tree.CreateDecorator<ConditionDecoratorNode>(child).SetCondition(perception);
    ...

### Crear nodo compuesto

Los parámetros son la lista de nodos hijo y un booleano que indica si el orden de ejecución es aleatorio o no.

    var selector = tree.CreateComposite<SelectorNode>(listOfChilds, false)
    var sequencer = tree.CreateComposite<SequencerNode>(listOfChilds, false)

<br>

## Crear una máquina de estados

Para crear un `FSM`:

    FSM fsm = new FSM();

Las FSM tienen dos tipos de nodos: Estados(`State`) y transiciones(`Transition`). 

### Crear estados
Para crear un estado debemos pasar un nombre y una acción:

    State State = fsm.CreateState("Action", action); 

### Crear transiciones
Para crear una transición debemos pasar un nombre, un estado origen, un estado destino, la percepción que la activa y la acción que realiza cuando se ejecuta. Si no se añade percepción la transición no se ejecutará.

    Transition transition = fsm.CreateTranstion("Transition", stateFrom, stateTo, perception, action);

<br>

## Sistemas de utilidad

Para crear un objeto `UtilitySystem`:

    UtilitySystem utilitySystem = new UtilitySystem(1.3f, 0f);

- El primer parámetro es la inercia del sistema, que es un multiplicador que se aplica a la utilidad del último elemento seleccionado al calcular la mejor acción. 
- El segundo es el umbral de utilidad, que es el valor mínimo de utilidad que debe tener un elemento para ser seleccionado.

Los nodos de un sistema de utilidad son de varios tipos:

|||
 :--- | :---
Acciones (`UtilityAction`) | Son nodos que puede seleccionar un sistema de utilidad para ejecutarlos.
Grupos (`UtilityBuckets`) | Agrupan acciones u otros subgrupos para darles prioridad frente otros.
Factores hoja (`Variable factors`) | Calculan la utilidad en base a una función.
Factores función (`FunctionFactors`) | Modifican la utilidad de un factor.
Factores fusión (`Fusionfactors`) | Agrupan la utilidad de varios factores.

### Crear acciones de utilidad
Los parámetros son el factor que determina la utilidad del nodo y la acción que ejecuta.

    utilitySystem.CreateUtilityAction(factor, action);
### Crear grupos de utilidad
Los parámetros son los elementos del grupo, el umbral de utilidad y la inercia (igual que en el sistema de utilidad). El último parámetro es la utilidad mínima que debe tener el grupo para tener prioridad.

    utilitySystem.CreateUtilityBucket(listOfElements, threshold, inertia, bucketThreshold);

### Crear factores hoja
Los parámetros son la función que calcula la utilidad y los valores que se usan para normalizar el resultado.

    utilitySystem.CreateVariableFactor(() => floatVariable, min, max);

### Crear factores función
Se pasa como parámetro el factor que modifica. Los parámetros específicos de cad tipo de factor se pasan después.

    utilitySystem.CreateFunctionFactor<LinearFunction>(factorChild).SetSlope(-.5f).SetYIntercept(1);
    utilitySystem.CreateFunctionFactor<CustomFunction>(factorChild).SetFunction(x => x * x);
    ...
    
### Crear factores fusión
Se pasa como parámetro la lista de factores hijo.

    utilitySystem.CreateFusionFactor<MinFusionFactor>(listOfChilds);
    utilitySystem.CreateFusionFactor<MaxFusionFactor>(listOfChilds);
    utilitySystem.CreateFusionFactor<WeightedFusionFactor>(listOfChilds).SetWeigths(listOfWeights);

## Nodo Inicial

El nodo inicial de un grafo es el primer nodo de la lista y tiene una función distinta según el tipo de sistema:
- Árboles de comportamiento: La raíz del árbol. No puede tener nodos padre.
- Máquinas de estados: El estado de entrada, que será ejecutado cuando se inicie la máquina de estados.
- Sistema de utilidad: El elemento que será seleccionado en caso de que la utilidad máxima no llegue al umbral mínimo, en este caso es el primer nodo que no sea un Factor. 

Para modificar el nodo inicial:

    behaviourGraph.SetStartNode(Node node)

## Entrar a un subgrafo

Un nodo puede contener un subgrafo si tiene una acción de tipo `EnterGraphAction`. Cuando se ejecute este nodo, se ejecutará el grafo que contiene. 

>En el siguiente ejemplo un árbol de comportamiento contiene una FSM en uno de sus nodos 

    BehaviourTree parentBT = new BehaviourTree();
    FSM subFSM = new FSM();
    EnterGraphAction subgraphAction = new EnterSubgraphAction(subFSM);
    ActionBTNode subgraphNode = parentBT.CreateLeafNode(subgraphAction);
 
## Salir de los subgrafos

La forma de salir de un grafo es **hacer que su ejecución termine, haciendo que su propiedad Status tenga un valor Success o Failure**. Para modificar este estado de un grafo se crean acciones de tipo `ExitGraphAction`. Siguiendo el ejemplo anterior, para salir de la FSM al BehaviourTree padre con un valor `Status == Success`:

    ExitGraphAction exitAction = new ExitGraphAction(child, Status.Success);
    State exitState = child.CreateState("exit", exitAction);

Cuando la FSM alcance el estado "exit", cambiará su estado a `Success`. El nodo del árbol que contiene la FSM también cambiará su estado a Success, continuando la ejecución.

> Los árboles de comportamiento también salen automáticamente al grafo padre al finalizar su ejecución, ya que cambian su estado al estado del nodo raíz.

> También se puede salir del subgrafo interrumpiendo la ejecución del nodo que lo contiene desde el grafo padre, por ejemplo si una máquina de estados ejecuta una transición desde el nodo que contiene la submáquina a otro nodo cualquiera o si un sistema de utilidad cambia el elemento seleccionado.

