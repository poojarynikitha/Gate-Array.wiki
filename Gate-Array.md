## Introduction 
* In view of the speed of prototyping capability,	the gate array (GA) comes after the	FPGA.
		
* Design implementation of
     *  FPGA chip is done with user programming,

     *  Gate array is done with metal mask design and processing. 

* **Gate array implementation requires a two-step	manufacturing  process:**

        * a) The first phase, which is based on generic (standard) masks, results in an  array of uncommitted transistors  on each GA	 
          chip.
        * b) These uncommitted chips can be customized later, which is completed  by defining the metal interconnects between the 
          transistors of  the array.

![image](https://user-images.githubusercontent.com/126642704/236994527-673b9fac-6593-400c-9c64-6867438bc45d.png)

 
* **In 1st step we are simply creating the large number of transistors using standard masks**
 * so we get a number of silicon wafers where the same large array of  transistors are fabricated.
* When we are fabricating something in a fab it will cost you money so when you fabricating in millions your total cost will be distributed or divided 
  among the number of items you are manufacturing so manufacturing this base so efforts in large numbers the total cost of the 1st step is getting 
  distributed among all these designs so per design cost of the step 1 becomes very less.

* **2nd step** is the actual customization where you complete the metal interconnections so the transistors which are fabricated you interconnect them in someway right so after this you get your final design.

## Features
* The GA chip utilization factor is higher than that of FPGA.	 
* The used chip area divided by the total chip area.	
* Chip	 speed is also higher.
	
    * More customized design	can be	achieved with metal mask designs.		
 * Typical gate array	chips can implement millions of logic gates.

<img src="https://user-images.githubusercontent.com/126642704/236996615-dee48b81-80e1-48f2-8ed1-d58e01ffa15e.png" height="400" width="400">

## Standard Cell Based Design
* **One	of the	most prevalent design styles**.
 * Also called semi-custom design style.
* Requires developing full custom  mask	set
* **Basic idea:**

     * Commonly used logic cells are developed, and stored in a standard cell library.

     * Typical library may contain a few hundred cells(Inverters,NAND gates, NOR gates,	AOI gates, OAI gates,2-to-1	MUX, D-latches,flip flops,etc.).

## Characteristic of the Cells
* Each	cell is designed with a fixed height.
    * To enable automated placement of the cells, and routing of inter-cell connections. 
    * A number of cells	can be abutted side-by-side to form rows.
* The power and ground rails typically run parallel to upper and lower boundaries	of	cell.
    * Neighboring cells	share a common power and ground bus.
* The input and output pins are located on the upper and lower boundaries of the cell. 

## Standard Cell Example
* Made to stack side by side	
 * Fixed height
 * Width can vary	
 * Can	abut at VDD	and	GND

![image](https://user-images.githubusercontent.com/126642704/236999181-457cf6d6-6936-4871-89fc-5b1589f4a1f2.png)

* All cells should have same height
* **a**  and **b** are the 2 input and **f** is the output.
* Inputs **a** , **b** are available vertically and output of the **1st** gate feeds the output of the **2nd** inverter.
* Here the two cells are touching each other so vdd is running on top and ground is running on bottom.
* When they are brought together and touch each other this vdd and ground lines become continuous.
* In this all the cells have to be of the same height because there are the same height you can put the cells side by side within a row and then any 
  number of cells which can fit in a row you can put them side by side just touching each other so the vdd will be on top and ground will be on bottom 
  and all the signal lines will be running vertically,they will be interconnected later on using some space which are available within the rows those are 
  called channels.

## Floorplan for Standard Cell	Design
* Inside the I/O frame which  is reserved for I/O cells, the chip area contains rows or	columns  of standard cells. 
    * Between  cell rows are channels for routing.
    * Over-the-cell routing is also possible.
* The	physical design and layout of logic cells ensure that	
    * When placed into	rows, their heights match.
    * Neighboring cells	can about side-by-side, which provides natural	connections	for power and ground lines	in each row.

## Standard Cell Layout 

![image](https://user-images.githubusercontent.com/126642704/237000808-eecf32dd-1747-46d9-a9d8-e61ec9e29f7f.png)

* This is the standard cell layout which shows 3 rows in which different cells and some of the interconnections are shown.
* Space between the rows is called channel.
* Through cells are the simple connection path from the top to bottom.
* Power supply and ground lines can be fed from two sides.


## Summary of Standard Cell
* We assume that cells are already available to us .
* Their layouts are available.
* Their geometries are very well defined, their heights are the same, the relative vertical positions of the vdd and ground lines are the same.
* So we can simply put the cells side by side .

## Full Custom Design
* Standard-cells based design is often called semi custom design.
      * The cells are pre-designed for general use.	
 * In the full custom design,	the ensure mask design is done a new without use of any	library.		
       * The development cost of such a design style is prohibitively high.
        * The	concept of design reuse is becoming popular to reduce the design cycle time	and cost. 

* The most rigorous	full custom design can be the design of a memory cell.
      * Static or dynamic.	
      * Since the same layout design is	replicated, there would not be any alternative to high density memory chip design.
 * For	logic chip design, a good compromise can be achieved by combining different design styles on the same chip.	 
      * Standard cells, data-path cells and PLAs.

* In real full-custom	layout	in which the geometry, orientation	 and placement of every	transistor is done individually by the  designer.	
  * Design productivity is usually very low	(typically 10 to 20 transistors  per day, per	designer).
  * In digital CMOS VLSI, full-custom design is rarely used due	to  the	high labour cost.
  * Exceptions	to this	include the design of high-volume	 products such as  memory	chips,	high-performance microprocessors and FPGA 
            masters. 

## Comparison Among Various Design  Styles

<img src="https://user-images.githubusercontent.com/126642704/237002101-39e911b9-3b16-4db1-ad40-6b2bcf56facf.png" height="500" width="500">

	 








 











 

 












 

