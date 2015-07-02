###Already implemented:

+ LeafNode
+ HorizontalNode
+ VerticalNode
+ GridNode
+ RectNode

###Probably need to implement 
+ FlowNode

###LeafNode

Each LeafNode contains exactly one Component.
LeafNodes are used only internally.

###HorizontalNode and VerticalNode

HorizontalNode and VerticalNode are used to layout Components horizontally and vertically.

###RectNode
RectNode layout children according to fractions (supplied as Rectangle2D).
For example Child added with Constraint

    new Rectangle2D.Double(0, 0, .5, .5);

will occupy top left Corner of target Container.

###GridNode
GridNode computes size of each cell according to preferred Size of Children in same row and same column.
Empty cells have always size(0,0).
GridNode determines grid Dimensions automatically.

###GridHelper
If you have to create big Formular, this may be challenging work to specify Rectangle for each Component.
Class GridHelper is designed to make such work easy.
First, you have to specify Grid Width. 
Second, add each component and specify how much cells should it take (horizontally).




