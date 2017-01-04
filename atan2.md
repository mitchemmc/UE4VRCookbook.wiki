## atan2
In trigonometry the tangent of an angle is equal to the length of the opposite side of a right angled triangle divided by the length of the adjacent side. 

![](https://drive.google.com/uc?id=0B5qGbn3OCAd8S2hDVVZuTzdMZkE)

The arc tangent or inverse tangent is simply the reverse of this. Given the result of the previous division the arc tangent will give us the angle between the opposite edge and the adjacent.

![](https://drive.google.com/uc?id=0B5qGbn3OCAd8aTV0OUo2QjRsRWM)

Finally, the atan2 function is just an extension to the atan function that takes 2 arguments (x,y) this allows the function to internally recover from the problem of a divide by zero error (when the length of the adjacent edge is zero) and also gather information about the signs of the edges to return a value in the appropriate quadrant
