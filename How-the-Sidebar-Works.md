## Creating the Drag and Drop
### Major files for this implementation:
* componentTypes.json: List of different SBGN component types 
* sbgnComponents.json: List of all SBGN components
* LoadMenues.js: functions to call and generate SBGN components 
* sketch.js: generating visual elements onto the page
* eventHandler.js: functions for UI on canvas


### Generating the Sidebar components
The ‘componentTypes.json’ consists of the category of different SBGN component types.  It covers the name and id of each category, and also where this component type should be implemented(side bar, or top bar). Finally, it also covers the name of the folder that has all the SBGN components of a specific type. 

_An example of what a component type looks like:_
>         "name":"Entity Pool Nodes",
>         "id":"pen",
>         "location":"side",            
>         "folder":"entity_pool_nodes/"

In the ‘sbgnComponents.json’ file, all the SBGN components are created with the matching ‘typeId’. For instance, ‘Empty Set’ is a type of Entity Pool Node, so its typeId would match the id of Entity Pool Nodes component type, which is "epn". 

_An example of what a SBGN component looks like:_
>         "name": "Empty Set",
>         "id": "empty-set",
>         "typeId": "epn",
>         "img": "empty-set.png",
>         "width": 60,
>         "height": 48,
>         "function": "() => {this.sketch.drag = [this.component, this.type];}"

The ‘LoadMenues.js’ file is the most important file for properly generating the SBGN components on the menu bars(side bar, and top bar). It consists of three classes: LoadMenues, ComponentType, and SBGN_Component. The SBGN_Component class accepts type and component as arguments, where type refers to the ‘id’ of the SBGN Component type/category, and component refers to the individual SBGN component from the ‘sbgnComponents.json’ file. If the location of the component’s type is equal to “side”, the component gets placed on the side menu bar, otherwise gets placed on the top menu bar (the top bar is covered in the next section). 

The ComponentsType class generates an instance of SBGN_Component object for each component. The components generated on the side bar are organized with ‘simulation.css’, where it generates an accordion-type of menu. The ComponentType class sets the parent of each component/button to ‘components’ div in ‘index.html’ and then creates subclasses/div from there for the organization of the accordion. 

The LoadMenues class stores all the components into an array, ‘typesList’, by generating instances of ComponentType for every SBGN component. Finally, the ‘sketch.js’ file loads everything on the page by generating an instance of LoadMenues.


### Drag from menu and drop on canvas
Each SBGN component in ‘sbgnComponents.json’ file has a “function” line, where it decides what to execute when a certain event is applied to the component. For the case of sidebar components, the drag variable is initialized, which is an array with the component itself in the first index, and its type in the second index. 

_An example of the function line in each component:_
>         "function": "() => {this.sketch.drag = [this.component, this.type];}"

In the ‘eventHandler.js’ file, the information of the ‘drag’ array is passed on. Once the mouse is released on canvas, the corresponding component is generated on the current mouse position. The details of the functionalities of the components and how they are generated is explained under [How the Canvas Works: Creating a Component].


## Trial and error
The first drag and drop function was implemented much differently compared to what we have now. All components were generated in ‘index.html’, rather than using the interaction between JSON files and Javascript.

_An example of how each component was generated:_
>         <img src="{% static 'simulationApp/images/entity_pool_nodes/empty-set.png' %}" title="Empty Set" id="epn1" onmousedown="idClicked = 'epn1'">

When a component is clicked, the onmousedown function gets triggered, setting the value of idClicked to the id of the clicked component. Then the ‘sketch.js’ file receives the id and sets it as a value of the drag variable, as long as the mouse is kept held down. 

>         if(idClicked!="empty"){
>                drag = document.getElementById(idClicked).src;
>                idClicked = 'empty';
>         }else{
>                drag = null;
>         }

When the mouse is released on canvas, it would create a new component using the image id in ‘drag’, on the current mouse location. 

Although this approach worked, we decided to go with the current(final) implementation to improve the efficiency of the code, and also to limit ourselves from depending on HTML files. The current implementation also makes it much easier and simpler to add new components to the website by using JSON files. 








