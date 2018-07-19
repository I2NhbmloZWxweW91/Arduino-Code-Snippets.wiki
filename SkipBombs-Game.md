In this Wiki page I will go through some interesting (at least for me😄) concepts. This will help to understand, change or debug the game. 

This game is operated by two main functions. One is for dropping bomb line from up to bottom and other is for moving the car. 

### 0. Handling a 8x8 Matrix

 ![1 img](https://github.com/I2NhbmloZWxweW91/Arduino-Code-Snippets/blob/master/img/intro.PNG)

I used [LedControl](https://playground.arduino.cc/Main/LedControl#MatrixControl) library and used both `setLed()` and `setRow()` functions.

<br>

### 1. Create bomb lines

<br>

**Method I**


We can use `setRow(addr,row,value)` function to set LEDs in a row simply by passing a 8 bit binary value. In this game I had to set LEDs HIGH which two of them are always near together. Hence there are 8 bits, we need to get all combinations that fulfill our requirement. Generally there are 256 (2^8) possibilities and going through them is painful. So I came with a simple solution as show below.

![Method 1](https://github.com/I2NhbmloZWxweW91/Arduino-Code-Snippets/blob/master/img/method1.PNG)

This is a picture of a single row and as you can see there is a particular decimal value for each LED combination. I took the addition of two of nearby columns.

If we pass decimal 192 to `setRow` function instead of a binary value, we can see first and second LEDs set to HIGH because 192(base10) = 11000000(base2). (that means we can directly pass decimal values too). However we need to generate them randomly. I did it using 
<br><br>
`decimal we need = random(0,2) * 192 + random(0,2) * 48 + random(0,2) * 12 + random(0,2) * 3`

Then removed two useless possibilities which are 255 and 0. 

<br><br>
**Method II**

In previous method every combination is generated automatically. Instead of that we can create them manually. To do this need to get all possibilities of 4 variables, which is 16(2^4). Then if we `replace("0","00").replace("1","11")` each binary value then we get what we need :) Then we can choose what to display randomly.

![Method 2](https://github.com/I2NhbmloZWxweW91/Arduino-Code-Snippets/blob/master/img/replace1.PNG)

There are pros and cons in both methods, somehow I think method II is better as it uses less variables than method I and easy to understand. Game still runs first method, feeling bored to update😜

