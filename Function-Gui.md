This class role is to print the function graph .This class use gui stdDraw to draw the function graph. 
This class include the according function:
initFromFile, saveToFile, drawFunctions(json_file), drawFunction(int width, int height, Range rx, Range ry, int resolution). 

### drawFunctions(json_file):
In this function we used json simple . 

###  drawFunction
The function drawFunction will draw a function with the gui stdDraw. To draw a function we will used a for loop that take every x that determined by function step and posting it in f(x) .


### initFromFile
The function will start reading the function only with "f(x)=" or with nothing before the function. The file should save in the project explorer file. 

### saveToFile
The function will save the function that we ask for in a txt file . The txt file name will determined by the name that we gave the function. The txt file will save in the project file source. 

# Notice:
* we used jshon simple in the function gui 
* initFromFile will get a function according the function condition, every line in the file should be a  function (complex function , monom or polynom)
* all the function will throws an exception if they will encounter an function that isn't answer the conditions

# Example:
For the file that contains:

0 )  java.awt.Color[r=150,g=209,b=4] f(x)= plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0)

1 )  java.awt.Color[r=214,g=66,b=126] f(x)= plus(div(1.0x+1.0 , mul(mul(1.0x+3.0 , 1.0x-2.0) , 1.0x-4.0)) , 2.0)

2 )  java.awt.Color[r=81,g=201,b=156] f(x)= div(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0) , -1.0x^4+2.4x^2+3.1)

3 )  java.awt.Color[r=178,g=160,b=245] f(x)= -1.0x^4+2.4x^2+3.1

4 )  java.awt.Color[r=159,g=184,b=124] f(x)= 0.1x^5-1.2999999999999998x+5.0

5 )  java.awt.Color[r=39,g=153,b=226] f(x)= max(max(max(max(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0)
 , plus(div(1.0x+1.0 , mul(mul(1.0x+3.0 , 1.0x-2.0) , 1.0x-4.0)) , 2.0)) , div(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0) , -1.0x^4+2.4x^2+3.1)) , -1.0x^4+2.4x^2+3.1) , 0.1x^5-1.2999999999999998x+5.0)

6 )  java.awt.Color[r=31,g=215,b=86] f(x)= min(min(min(min(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0) 
, plus(div(1.0x+1.0 , mul(mul(1.0x+3.0 , 1.0x-2.0) , 1.0x-4.0)) , 2.0)) , div(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0) , -1.0x^4+2.4x^2+3.1)) , -1.0x^4+2.4x^2+3.1) , 0.1x^5-1.2999999999999998x+5.0)

We will get the draw :
![WhatsApp Image 2019-12-10 at 17 53 45](https://user-images.githubusercontent.com/57361588/70557043-b9829100-1b8a-11ea-9cca-5e6386490bb4.jpeg)


We will get the print :  
0 )  java.awt.Color[r=150,g=209,b=4] f(x)= plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0)

1 )  java.awt.Color[r=214,g=66,b=126] f(x)= plus(div(1.0x+1.0 , mul(mul(1.0x+3.0 , 1.0x-2.0) , 1.0x-4.0)) , 2.0)

2 )  java.awt.Color[r=81,g=201,b=156] f(x)= div(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0) , -1.0x^4+2.4x^2+3.1)

3 )  java.awt.Color[r=178,g=160,b=245] f(x)= -1.0x^4+2.4x^2+3.1

4 )  java.awt.Color[r=159,g=184,b=124] f(x)= 0.1x^5-1.2999999999999998x+5.0

5 )  java.awt.Color[r=39,g=153,b=226] f(x)= max(max(max(max(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0)
 , plus(div(1.0x+1.0 , mul(mul(1.0x+3.0 , 1.0x-2.0) , 1.0x-4.0)) , 2.0)) , div(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0) , -1.0x^4+2.4x^2+3.1)) , -1.0x^4+2.4x^2+3.1) , 0.1x^5-1.2999999999999998x+5.0)

6)  java.awt.Color[r=31,g=215,b=86] f(x)= min(min(min(min(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0) 
, plus(div(1.0x+1.0 , mul(mul(1.0x+3.0 , 1.0x-2.0) , 1.0x-4.0)) , 2.0)) , div(plus(-1.0x^4+2.4x^2+3.1 , 0.1x^5-1.2999999999999998x+5.0) , -1.0x^4+2.4x^2+3.1)) , -1.0x^4+2.4x^2+3.1) , 0.1x^5-1.2999999999999998x+5.0)

