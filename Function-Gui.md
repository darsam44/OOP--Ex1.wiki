This class role is to print the function graph .This class use gui stdDraw to draw the function graph. 
This class include the according function:
initFromFile, saveToFile, drawFunctions(json_file), drawFunction(int width, int height, Range rx, Range ry, int resolution). 
Notice:
*we used jshon simple in the function gui 
* initFromFile will get a function according the function condition, every line in the file should be a complex function
* all the function will throws an exception if they will encounter an function that isn't answer the conditions