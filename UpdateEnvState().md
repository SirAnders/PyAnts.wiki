This function updates the state of the environment object. The position state matrix for the i'th ant is padded with enough zeros at the margins as to avoid going out of scope when masking.

After zero padding it's important to see that the dimension of the square mask matrix in relation to the size of the circle made by the ant on the screen (which is approximated with a square in the environment) is :  dim(Mask) = (2*size-1)             (size is the radius of the circle)

<img src="https://i.imgur.com/nnNO5fA.png" width=50% height=50%>

<img src="https://i.imgur.com/xdpZ9PE.png" width=50% height=50%>
