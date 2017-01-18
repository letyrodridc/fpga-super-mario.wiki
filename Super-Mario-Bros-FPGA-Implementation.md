Welcome!!!

This is a small project that uses sprites to build Mario Bros Levels in a Xilinx Spartan 3 FPGA Board.

The game could be display in a monitor connected to the FPGA VGA port and the resolution would be 640x480.

As I said before, the project use the sprite technique to build each level. There is a portion of the FPGA memory that it would hold small images 32x32 size and each level would be built using those images according to the defined in level map.

Each 32x32 images has a code. For example, 

 


The level map is a 15 x 20 matrix with the image code that should be in each place.

