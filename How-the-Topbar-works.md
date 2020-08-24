The general process of generating the elements on the Topbar is the same as how it is explained for the sidebar in [Generating the Sidebar components]. However, the elements of the Topbar do not have the drag and drop feature. 

## Selecting Arcs
### Major files for this implementation:	
* Same as [Creating the Drag and Drop]

### Generating the Topbar components
As introduced, generating the topbar components is the same as how the sidebar components are generated. However, the main difference is that instead of setting a value to the drag variable, selecting the arcs initializes the select variable. In the ‘eventHandler.js’ file, it checks which arc is selected by checking the id of the select variable and sets the edge type to this value.
>       sketch.edgeType = sketch.select[0].id;
In ‘edge.js’ file, each edge type (arc) has different implementations for the sake of representation on canvas. These different representations are implemented using P5.js’ shape functions such as line() and rect(). The details of the functionalities of the edges and how they connect components together are explained under [How the Canvas Works: Creating an Edge].

## Undo/Redo/Delete Buttons
### Major files for this implementation: 
* eventHandler.js: functions for UI on canvas
* stack.js: standard stack class 
* action.js: functions for undo and redo actions

### Saving actions to undo and redo stacks
The ‘action.js’ file is used to keep track of all the action/event that happens on the canvas. It uses ‘stack.js’ file to create two major stacks, which are undoStack and redoStack. 

Here are the cases where new actions get added to the undoStack; dropping a new component on canvas, connecting a new edge between components, deleting a component, and moving of components. Following, the redoStack is the opposite of undoStack, in a sense that it saves the actions from undoStack in reverse when the redo button is clicked. When undo() function is called, the most recent action added to undoStack gets removed from the stack and gets added to redoStack, and vice versa. Basically, all actions/events that occur on canvas are bounced around between these two stacks. 

Selecting multiple components and edges to perform the same action counts as one action, rather than an action per component/edge. For example, if the user selects multiple components and deletes all of them at the same time, it counts as one delete action. If the user clicks the undo button after deleting multiple components at once, all the components that just got deleted will reappear at the same time. This is possible because there is a class named ActionGroup, which takes an array of actions that collects all the actions for each component/edge and merges them as a single action. 

### Deleting components and edges
When a component is selected to be deleted, we use the splice() method to completely get rid of this component from allComponents, which is the array that keeps track of all existing components on the canvas. 
>       this.sketch.allComponents.splice(this.sketch.allComponents.indexOf(this), 1);
(**_this_** indicates the currently selected component)

This action - the deletion of a component - also gets pushed to undoStack. A specific difference here is that when you delete a component, any arcs that are attached to this component also get deleted. Each component has its own array called connectedEdges, which is used to keep track of all the edges that are connected to itself, which makes it possible for the deletion of all these elements as a single action. 

Deletion of an edge(connecting arc) follows the same process as components, where the selected edge gets removed from the allEdges  array and the action gets pushed to undoStack. Except, when you delete an edge, the connected components don’t get deleted as well, because components can exist by itself, unlike edges. 

Additionally, the delete function is implemented directly under the ‘eventHandler.js’ file instead of the ‘action.js’ file, for it is a matter of each individual element getting deleted, rather than an ambiguous action being deleted. 


## Trial and error
The first approach to implement undo/redo/delete buttons were done by creating a function and an array for each of these buttons in the ‘sketch.js’ file. We didn’t follow this implementation far enough to say if it would’ve been successful or not, but we decided to come up with a different approach (which is what we have now) because the code was getting too complicated. There were too many different arrays to keep track of, but now we only have two stacks to take care of. 

The undo/redo/delete buttons were activated like the connecting arcs; checking the click id to check which action to take. In ‘sketch.js’ file, there was an array that kept track of all action types in strings, such as ‘create’ and ‘delete’. Whenever a new component is added to the canvas, ‘create’ gets pushed to this array, and so on. When a component was deleted, the index of the component got pushed to an array called deletedComp, and the actual component got pushed to an array called savedComponents. The purpose of having one array that kept track of the index and another that saved the components was to not mess with the order of creation of each component so that it can be retrieved in the right order when clicking on the undo or redo button later. 

_What the delete button used to look like:_
>      if (sketch.selectedComp!=-1){
>              sketch.saveComponents.push(sketch.allComponents[sketch.selectedComp]);
>              sketch.allComponents.splice(sketch.selectedComp, 1);
>              sketch.backRecent.push('delete');
>              sketch.deletedComp.push(sketch.selectedComp);
>              sketch.selectedComp = -1;
>       }

Undo and redo buttons were structured similarly, which required their own arrays as well. After experimenting with this method, we realized that this pattern of events resembles the basic functions of a stack class. And because we realized having a different array for each different type of event makes the code too complicated and inefficient, we decided to group all these events(undo/redo/delete) as action, and specify which action it is in the constructor. The constructor takes two parameters, element and details, and details is where we indicate the action type.

_What deleting a component looks like now:_
>       actions.push(new Action(this.sketch.allComponents[i], {"actionType": "delete",}))

We decided to go with this implementation instead of our first approach because it 
organizes the code better and works much more efficiently by using a couple of stacks 
than using many arrays.
