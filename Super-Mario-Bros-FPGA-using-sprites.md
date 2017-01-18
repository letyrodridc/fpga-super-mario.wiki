As I said before, the project use the sprite technique to build each level. 

The 640x480 screen is divided in small pieces of 32x32 pixels:

[[https://github.com/letyrodridc/fpga-super-mario/blob/master/informe/imgs/pantalla.jpeg|alt=screen]]

There is a portion of the FPGA memory that it would hold small images 32x32 size and each level would be built using those images according to the defined in level map.

Each 32x32 images has a code. For example, 

[[https://github.com/letyrodridc/fpga-super-mario/blob/master/informe/imgs/sprites.jpeg|alt=sprites]] 

The level map is a 15 x 20 matrix with the image code that should be in each place. For example, if a map indicates in its first position the value 00010 (binary), in position 230 the value 11000 and in the position
231 the value 11001. The code will replace 3 squares on the screen:

[[https://github.com/letyrodridc/fpga-super-mario/blob/master/informe/imgs/reemplazo.jpeg|alt=replace]]

And the rest is completed with light blue:

[[https://github.com/letyrodridc/fpga-super-mario/blob/master/informe/imgs/reemplazoazul.jpeg|alt=replacerest]]

