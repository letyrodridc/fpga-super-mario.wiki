## Mario Module

The Mario module consists of two modules. 

The first one VGA_SYNC module is in charge of implementing VGA synchronization and making possible the transfer for each RGB pixel to the VGA port to be displayed on screen.

And the second one, called a BITMAP_GEN is responsible for determining the color of the pixel to be displayed depending on the position x and position y of the screen sweep.

![Mario_module](https://github.com/letyrodridc/fpga-super-mario/blob/master/informe/imgs/dis_mario.jpeg)

### VGA_SYNC Module

Implementation extracted from the book: FPGA Prototyping by Verilog Examples author Pong P. Chu.

### BITMAP_GEN Module

BITMAP_GEN receives from the video module the values **pix_x** and **pix_y** corresponding to the current position of x and y in the display VGA sweep, a **video_on** value that indicates if the sweep is in a visible area of the screen, two **Btn** values corresponding to the right and left buttons, ***clk** the system clock and lastly, **reset**.

This is the BITMAP_GEN module design:

![Bitmap_gen_module](https://github.com/letyrodridc/fpga-super-mario/blob/master/informe/imgs/dis_bitmap_gen.jpeg) 

The submodules **map_address_log**, **sprite_address_logic** and **pixel_logic** are implemented within the module using wired logic.

The overall objective of the module is to output 1 byte with the corresponding RGB (RRRGGGBB) value, according to the map and the sprites, for the x and y received as input.

To determine which RGB corresponds it should:
1. Find which sprite to display in that position x and y according to the map
2. Once you have the sprite ID (5 bit value), find that pixel corresponds to it within the sprite.

In addition, there is a **btn** entry that has 2 bits, the first one indicates if the left button was pressed and the second, if the right one. These buttons are connected to a debounce and serve to move the map on the screen to the left or right respectively.

For more information, check out "informe" folder (in spanish) or contact me!
