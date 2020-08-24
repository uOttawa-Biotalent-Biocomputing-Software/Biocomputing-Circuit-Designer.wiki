## Canvas Property
### Major files for this implementation:	
* grid.js: handling the movement of the canvas
* sketch.js: generating visual elements onto the page
* p5.js: main javascript language library for UI implementation
* eventHandler.js: functions for UI on canvas

### Creating the canvas
For the general implementation of our website, we decided to use a javascript library named p5.js, which is great for UI with graphics. There are two main functions that are mandatory to be included in a p5.js canvas; setup() and draw() functions. The setup() function is used to initialize any settings we want to have on our page when we start the program. The draw function is where all the events and variables that you want to add in by interacting with the canvas. Generally, the main difference between these two functions is that the setup() function only runs once in the beginning, and the draw() function keeps getting updated throughout the execution of the program.

We decided to put both these functions and other p5.js functions (mousePressed(), mouseReleased(), etc) in ‘sketch.js’ file. In the setup() function, the canvas is created with createCanvas() p5.js function with width and height variables instead of fixed numbers. Therefore, although the canvas is only created once, weight and height can change anytime. It also loads both of the sidebar and topbar menus. 

_What the setup() function looks like:_
>         let cnv = sketch.createCanvas(sketch.wanted_width, sketch.wanted_height);
>         sketch.pixelDensity(1);
>         sketch.menu = new LoadMenues(sketch, sketch.grid);
>         sketch.resize();

### Changing canvas properties 
There are two major properties you can change for the drag and drop canvas: the size and the location/position. Both of these implementations use the grid object, an instance of the class of ‘grid.js’ file. 

The size of the canvas is adjustable with the mouse wheel. If you scroll up, the canvas zooms in, and if you scroll down, the canvas zooms out. As you can see in the setup() function, resize() function is called. This function is used to get the current dimension of the canvas by using the current scroll height and scroll width. The resize() function is called whenever the mouse wheel is used within the canvas. This function is first called in sketch, which directs it to the resize() function in eventHandler, which finally directs to the one in ‘grid.js’ file. Although it is possible to do all the calculations in the first resize() function in sketch, we decided to put it in grid for the sake of organization and easier access to related variables, such as the ones that represent the mouse location. 

_First called in sketch, directs to evenHandler:_
>         sketch.mouseWheel = (event) => {sketch.eventHandler.mouseWheel(event)}
_Called in eventHandler, directs to grid:_
>         mouseWheel(event) {
>                 if(this.sketch.mouseX<0){return;};
>                 if(this.sketch.mouseY<0){return;};
>                 this.sketch.grid.resize(-event.delta/1000);
>          }
_Implementation of resize() in grid:_
>          resize(deltaScalingFactor) { //resize implementation... }

Also, not only the resize() function is used to determine the size of the canvas, but also updates the components’ coordinates according to the changes made.

Moving the canvas works by the user moving around the mouse while holding it down. For the canvas to move around, the mouse should not be pressed on any components or edges, but only on a blank space on the canvas. The key point to keep in mind is that when the canvas is dragged and starts moving around, it is actually that all the components and edges on the canvas are moved around, and the canvas is staying still. When the mouse starts dragging around, all the components’ positions are updated using the updatePosition() function in the ‘components.js’ file. There is no need to update the edges’ positions since they will follow around the components that they are connected to, as each edge is to stay connected on the same nodes of two components. 


## Creating a Component
### Major files for this implementation:
* component.js: setting property of each component
* contour.js: used to create nodes on vertices of components
* vertex.js: setting nodes properties

### Generating components on canvas
When a component gets dropped on canvas (when the mouse is released on canvas while drag value is not null), the selected component is created on the current mouse position, with all calculations considered (the current size of the canvas, etc). As it was mentioned in [How the Topbar Works: Undo/Redo/Delete Buttons], creating a new component pushes new action to undostack. The component is created on canvas by pushing a new Component object, which takes the component itself, the type ID, the x and y coordinates, and also its distinct ID. 

A distinct ID that gets assigned to each component is important because when components are clicked, they are distinguished by their IDs. The clicked component is added to the active array in Component class; we save it to an array so that more than one component can be stored, in case the user selects multiple components. The user can select multiple components by holding down the Ctrl key when they’re clicking on the desired component (addToActiveComponents()). If the user clicks on a new component while not holding down the Ctrl key, the active array gets renewed with only the component that was just clicked (setActiveComponent()).

_Selecting multiple components or new component:_
>        if(sketch.keyIsDown(17)) {
>        	Component.addToActiveComponents(comp);
>        } else {
>               Component.setActiveComponent(comp);
>               Edge.activeEdges = [];
>        }
(_17_ is key code for Ctrl key)

### Component properties
Each component has its own RectangleContour object (found in ‘contour.js’ file) assigned to it. This object is used to locate nodes on the edges of the components. The nodes appear when a component is clicked. They are used to connect two components with an edge(arc). More information about nodes and edges can be found under  [How the Canvas Works: Creating an Edge].

The location of the component can change by dragging it around. When a component is clicked, the startMoving() function is called, which sets the moving state to true and have the component follow around the mouse until it’s released. When the mouse is released, stopMoving() function is called, setting the moving state to false. This function also pushes the ‘move’ action to the undoStack, so that it would allow the users to undo moving a component around by accident.  


## Creating an Edge
### Major files for this implementation:
* edge.js: setting property of different type of edges
* vertex.js: setting nodes properties

### Connecting edges between components
Unlike the sidebar components, edges don’t have the drag and drop feature. Instead, you can click on the desired arc and that would change the edge property. The default arc for edges is set to catalysis, meaning that unless the user selects a different arc, the edge that connects components will be of the catalysis type. Implementation for selecting the edge type is described under [How the Topbar Works: Selecting Arcs].

An edge can be created by dragging the mouse from one node to another. If the mouse is released anywhere other than nodes, the edge will not be created as it has no destination. Each node on the components is an individual Node object. Therefore, we can check for each node if the mouse is clicked on it or not using the getIsMouseOver() function. In ‘eventHandler.js’ file, when the mouse is pressed on a node, a new edge is created based on the currently selected node (clickedNode). Even before the mouse lands on another component’s node, a new edge object is pushed to the allEdges (just like allComponents but for edges)array, but its state is set to 0 so that the end of the edge is connected to the current mouse position. Finally, when the mouse is released on another node, the created edge changes its type to 1 so that the edge connects to the node instead of the mouse position. If the mouse is not released on another node, that edge just gets removed from the allEdges array.

_In mousePressed() - if mouse is clicked on a node:_
> 	if(comp.isMouseOverNode()) {
>        	new Edge(Component.clickedNode, sketch, sketch.edgeType)
>              drawEdge = true;
>              Edge.isDrawingNewEdge = true;
>        }
In mouseReleased() - if mouse is released on a node:
>        let valid = sketch.allEdges[sketch.allEdges.length -1].isOnANode();
>        if (valid) {sketch.allEdges[sketch.allEdges.length -1].changeState(1);}

Edges have some similar functions to components. It also checks for all selected edges using a distinct ID for each edge. It can also be deleted individually or in groups. As mentioned under [How the Topbar Works: Undo/Redo/Delete Buttons], edges are automatically deleted when a connected component is deleted.

## Trial and error 
Our first implementation for selecting edges was to use arctan to find the angle relative to 0° of our 3 vectors. We were having problems with angles past 180°. With a bit more research, we were able to find a P5 function that allowed us to bet the angle between 2 lines. That was how we were able to conclude if when the mouse was clicked, it was near an edge.

>        let angle = (this.sketch.createVector(
>               tempVector.x-this.v1.x, tempVector.y-this.v1.y)).
>               angleBetween(this.sketch.createVector(this.v2.x-this.v1.x, this.v2.y-this.v1.y))

When deleting multiple components and edges and undoing that action, each component would reappear one at a time. To simplify this task, we created an ActionGroup class in ‘action.js’ file. All selected components and edges were added to an Action Group when an action on the selected group was taken. This way in all one action, they would disappear and reappear at once. 
