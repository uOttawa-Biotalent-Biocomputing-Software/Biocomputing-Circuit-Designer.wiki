Component.js can be found: website/biocomputingWebsite/simulationApp/static/simulationApp/component.js

Component.js is the javascript file that controls the attributes, reactions, and properties of all 'components' on the webpage. When using the drag and drop canvas users have the options to choose between numerous SBOL components, although each look different because of the graphics from the SBOL library, when they are placed on the canvas the way the connect to one another is controlled by Component.js.

The static 'active' is an array that will hold all components added to the drag and drop. 

1. constructor(): As shown in the code the constructor initializes a number of parameters. 

2. calculatePadding(): This function allows for components to be shown on the canvas 

3. update(): This function calls updatePosition(), show(), sketch.stroke(), and rectangleContour.update()

4. updatePosition(): If the position of a component is changed based on the movement of the mouse this function will update the position as such.

5. show(): This function will retrieve the real coordinates (x and y). 

6. isMouseOver(): As stated this function returns true or false; true if the mouse is over the components (by comparing the realX and realY coordinates and the coordinates with the padding factors), or false if not.

7. startMoving(): 

8. stopMoving(): Once the component has been 'moved' and is placed onto the spot on the canvas the component will no longer be 'moving' therefore this.move is assigned a false boolean, the Offset is reset, and the cursor is readjusted with reference to the grid.

9. calculateOffset(): This function is responsible for calculating where the mouse is located relative to x and y of the component.

10. resetOffset(): This function is responsible for readjusting the x and y component with the new offset when the mouse is released. The offsetX and offsetY values are taken from calculateOffset, and then are readjusted to 0.

***NOTES FOR TEAM TO READ***
1. I am going to skip over explaining; getNextId(), isInActive(), resetActiveComponents(), addToActiveComponents(component), setActiveComponent(component), beginUpdate() because they are all self explanatory and seem unnecessary to add. 

2. nextId doesnt seem to be used anywhere else? Is it used in another js file? If not I will skip over explaining it.

3. I didn't go into detail about the constructor because again it seemed very self explanatory (initializes everything). Anything to add?

4. calculatePadding(), updatePosition(), show(), isMouseOver()... --> more details? Please review thank you

**END**

