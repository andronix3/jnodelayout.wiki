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



