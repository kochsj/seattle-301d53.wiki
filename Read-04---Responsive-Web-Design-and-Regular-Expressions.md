"grid" is a display property in css that organizes the elements in html based on a grid. Like graph paper. 

Give a containing element a property of 'display: grid' and the children elements will behave within that grid environment.

Here are some of the many grid properties that can be applied to the containing and children elements:

grid-column-start - tells children which column to start from inside the grid container
grid-column-end - tells children which column to end at inside the grid container
grid-row-start - tells children which row to start at inside the grid container
grid-row-end - tells children which row to end at inside the grid container

grid-column(start/end) - shorthand: takes in the start and end point. separated by forward slash '/'
grid-row(start/end) - shorthand: takes in the start and end point. separated by forward slash '/'

grid-area(row-start / column-start / row-end / column-end) - shorthand: takes in 4 values and targets an area of the containing grid element

order - property that functions like z-index. (0 by default) higher order means that element is displayed after/later than the sibling elements. lower order means element is displayed before/earlier.

grid-template-columns - property of parent/containing element (display:grid;) defines the number of columns and the width of the columns. Number of columns is determined by the number of width's you provide. separated by spaces

grid-template-rows - property of parent/containing element (display:grid;) defines the number of rows and the height of the rows. Number of rows is determined by the number of heights you provide. separated by spaces

repeat([numberOfRows/Columns], [width/heightOfEach]) - shorthand: can use repeat(x,y) inside of the grid-template-rows/columns property to repeat the same width/height for the number of rows/columns you would like. if you want them all to be identical

fr (fractional units) - Sets widths/heights based on a fraction of the containing element's width/height. (ex. [1fr 3fr 2fr] == [1/6, 3/6, 2/6])

