This class role is to print the function graph .This class use gui stdDraw to draw the function graph. 
This class include the according function:
initFromFile, saveToFile, drawFunctions(json_file), drawFunction(int width, int height, Range rx, Range ry, int resolution). 

### drawFunctions(json_file):
The function drawFunction will draw a function with the gui stdDraw. To draw a function we will used a for loop that take every x that determined by function step and posting it in f(x) .

### drawFunction
In this function we used json simple .

# Notice:
* we used jshon simple in the function gui 
* initFromFile will get a function according the function condition, every line in the file should be a  function (complex function , monom or polynom)
* all the function will throws an exception if they will encounter an function that isn't answer the conditions