# Sort Tile Recursive Algorithm

The algorithm used for r tree creation. 

## Assumption:
* The 2-dimensional dataset to be stored in R tree has 100,000 data points
* x and y coordinate have a range (0 to 100,000)
* Maximum number of elements stored in a leaf (M) = 10

## Sort-Tile-Recursive Algorithm:
* Order data points in 10000 [D/M] consecutive groups of M data points. Each group of M points will be placed in the same leaf level node    
* Load the 1000 [D/M] groups of rectangles into pages. Store the (MBR, page-number) for each leaf-level page into a temporary location
* The page-numbers are used as the child pointers in the nodes of the next higher level. Recursively pack MBRs into nodes at the next level, proceeding upwards, till root node

## Ordering of data points
* The data points are sorted by x coordinate and data space is tiled to have "sqrt(D/M)" nodes
* As D is 100,000 and M is 10 the data space is tiled into 100 vertical slices (sqrt(D/M))
* Points in each slice are sorted by y coordinated and packed in nodes of length M (10)

# R tree creation
The R tree is created as follows:
* The data points given are read from csv file loaded into a list
* 100 slices are created based on the value of x coordinate. Slice 1 has points with x value >= 0 and x < 1,000, Slice 2 has points with x value >= 1,000 and x < 2,000……, Slice 50 has points with x value >= 50,000 and x < 51,000………., Slice 100 has points with x value >= 99,000
* Data points in each slice are sorted by y coordinate
* 100,000 Data points from slices are filled in 10,000 leaf nodes in consecutive batches of 10
* MBR is created for each Level_3 child node
* 1,000 Level_2 child nodes are created with each child node pointing to 10 consecutive leaf nodes and MBR is created for them
* 1,00 Level_1 child nodes are created with each child node pointing to 10 consecutive level_2 child nodes and MBR is created for them
* 10 Root nodes are created with each child node pointing to 10 consecutive level_1 child nodes and MBR is created for them

# Function Description
## Brute force search algorithm
### brute_force_range_query(range_query)
It takes as input the range query having coordinates x1, x2, y1, y2 and returns the points inside it. The function is repeated for all range queries. The pseudo-code is

_**brute_force_range_query(range_query):**_

Initialise query result counter to 0

for each point p in the dataset (in memory)

 	if p intersects q

                        Increment query result counter by 1

Return result counter

## Functions for creating R tree creation
### MBR(input_coordinates)

It takes 2-dimensional points as input and returns the coordinates of Minimum bounding region. 

For given points the function returns in list data type minimum x coordinate value (x_0 ), maximum x coordinate value (x_1 ), minimum y coordinate value(y_0 ), maximum y coordinate value (y_1 ).

_**MBR(input_coordinates):**_
Initialise minimum and maximum x and y coordinates

for each point p in the input coordinates
  
 	if x coordinate is less than current minimum x coordinate

		set minimum x coordinate as the x coordinate

for each point p in the input coordinates
  
 	if y coordinate is less than current minimum x coordinate

		set minimum y coordinate as the y coordinate

for each point p in the input coordinates
  
 	if x coordinate is more than current maximum x coordinate

		set maximum x coordinate as the x coordinate
 
for each point p in the input coordinates
  
 	if y coordinate is more than current maximum x coordinate

		set maximum y coordinate as the y coordinate
                    
Return (minimum x coordinate, maximum x coordinate, minimum y coordinate, maximum y coordinate )

## Functions for searching using R tree
### is_intersecting(range_query,mbr)
The function takes the range query and mbr coordinates as input. It returns True if they are intersecting.

The range query and mbr are not intersecting if anyone of the following occurs:
* The mbr is right of range query
* The mbr is left of range query
* The mbr is above range query
* The mbr is below range query

The function checks for above conditions and returns False if either is satisfied, else it returns True. The pseudo code is:

_**is_intersecting(range_query,mbr):**_

Take coordinates of mbr as x1: minimum x coordinate, x2 : maximum x coordinate, y1 :  minimum y coordinate, y2 : maximum y coordinate

Take coordinates of range query as l1: minimum x coordinate, l2 : maximum x coordinate, l3 : minimum y coordinate, l4 : maximum y coordinate

If x1 > l2 or x2 < l1
      
	Return False

If y2 >m1 or y1 < m2
      
	Return False

Return True

## is_bounding
The function takes the range query and mbr coordinates as input. It returns True if the range query is inside the mbr. The pseudo code is as follows

_**is_intersecting(range_query,mbr):**_

Take coordinates of mbr as x1: minimum x coordinate, x2 : maximum x coordinate, y1 :  minimum y coordinate, y2 : maximum y coordinate

Take coordinates of range query as l1: minimum x coordinate, l2 : maximum x coordinate, l3 : minimum y coordinate, l4 : maximum y coordinate

Return (y1 > m1 and x1 < l1   and y2 >m2 and x2 < l2 )

## r_tree_algorithm
The function takes the range query and mbr coordinates of all levels as input. It returns the intersecting coordinates. It works as follows
* It first checks the mbr of the root elements is intersecting with the range query. For the r tree created there are 10 elements in the root
* If there is an intersection of a root element mbr  with query range then checks for intersection with mbr of elements in the level2 child nodes corresponding to the intersected root node
* If there is an intersection of an element in level2 node then it checks for intersection with mbr of elements in the level1 child nodes corresponding to the intersected level2 child node
* If there is an intersection of an element in level1 node then it checks for intersection with mbr of elements in the leaf corresponding to the intersected level1 child node
* If there is an intersection of an element in leaf node then it checks if the points in leaf node are inside search query. If so it increases the count of intersected points by 1.

The pseudo code is as follows
_**r_tree_algorithm(range_query,dict_root_MBR,dict_level1_child_MBR,dict_level2_child_MBR,dict_leaf_MBR,dict_leaf):**_

Initialise query result counter to 0

for each element in the root node

     if mbr intersects query

          for each element in the level 2 child node corresponding to in intersected root node

               if mbr intersects query

                    for each element in the level 1 child node corresponding to intersected level 2 child node

                         if mbr intersects query

                              for each element in the leaf corresponding to intersected level 1 child node

                                   if mbr intersects query

                                        if point intersect query

                                             Increment query result by counter by 1

Return result counter

### Query Execution

For each query in given range queries, the algorithm (brute force/ rtree search) is applied to get a count of intersecting points

# Requirement Description
## OS Requirement

Minimum System Requirements
* Processors: Intel Atom® processor or Intel® Core™ i3 processor
* Disk space: 1 GB
* Operating systems: Windows* 7 or later, macOS, and Linux
* Python versions: 3.6.X

## Environment
The python file is opened with IDLE and run. IDLE (short for an integrated development environment or integrated development and learning environment) is an integrated development environment for Python, which has been bundled with the default implementation of the language.

## Libraries used
### Csv
The csv module implements classes to read and write tabular data in CSV format. It allows programmers to say, “write this data in the format preferred by Excel,” or “read data from this file which was generated by Excel,” without knowing the precise details of the CSV format used by Excel.
 
### Time
Time.time() function has been used.
Return the time in seconds since the epoch as a floating-point number. The specific date of the epoch and the handling of leap seconds is platform dependent. On Windows and most Unix systems, the epoch is January 1, 1970, 00:00:00 (UTC) and leap seconds are not counted towards the time in seconds since the epoch. 

## Placement of Input Files
* The 100,000 input data points are placed in the comma-separated file: Data.csv in the location of python file: R tree implementation
* The test queries are placed in the comma-separated file: Test_Query.csv in the location of python file: R tree implementation

Note: The CSV files should not have any headers

## Output Files
The following empty CSV files should be present in the location of python file: R tree implementation

On execution of R tree implementation.py using IDLE following data is stored as follows:
* leaf_Nodes: The points stored in leaf nodes
* leaf_MBR: MBR (x1,x2,y1,y2) of leaf nodes
* level2_MBR: MBR (x1,x2,y1,y2) of level 2 child nodes
* level1_MBR: MBR (x1,x2,y1,y2) of level 1 child nodes
* root_MBR: MBR (x1,x2,y1,y2) of root elements
* Brute_force_result: Result of Brute force algorithm implementation
* R_tree_result: Result of search using R tree


