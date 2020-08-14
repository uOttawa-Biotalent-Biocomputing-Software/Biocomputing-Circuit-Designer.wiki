Grid.js can be found: website/biocomputingWebsite/simulationApp/static/simulationApp/grid.js

Each individual component has it's own 'grid' and when a component is created a new grid is created. Grid.js controls all the attributes and characteristics of these grids.

1. constructor(sketch): initializes elements such as Offsets, move (false/true), sketch, and the scalingFactor.

2. cursorMove(): when this function is called the the cursor will be moving and this will change the style of the cursor.

3. cursorNormal(): when this function is called the the cursor will not be moving and this will change the style of the cursor (to the default).

4. resize(deltaScalingFactor): the resize function takes one element as an input - deltaScalingFactor. If this number is less than 0 and the scalingFactor of the grid is less than 0.15 OR if this number is greater than 0 and the scalingFactor of the grid is less than 20, than the scalingFactor of the grid will be changed (equation in code), and the 'x' and 'y' of the components will also be adjusted. 

5. startMoving(): This function changes this.move to true and calls this.cursorMove()

6. stopMoving(): Similarly, this function changes this.move, and calls this.cursorNormal(), but also call this.resetOffset()

7. calculateOffset(): If the component is not moving the .mousePressOffsetX will be updates to equal the '.sketch.mouseX/Y' value.




***NOTES TO READ HERE***
1. constructor --> fine to leave it simple? remove alltogether?
2. cursorNormal/Move() --> more detail?
3. resize(): I didnt want to add too much of an explanation as the code describes the details, but is what's written not detailed enough? Should I explain what x and y are and the details of the update?
4. calculateOffset(): I dont know what sketch.mouseX exactly is, I assume it is the coordinate of the mouse on the sketch? Not sure please clarify thank you
6. getSize() seemed self explanatory so I omitted an explanation
7. **Explanation of what xOffset/yOffset, mousePressOffsetX/mousePressOffsetY is** 

