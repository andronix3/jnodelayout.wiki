###Already implemented:

+ LeafNode
+ HorizontalNode
+ VerticalNode
+ GridNode
+ RectNode

###Probably need to implement 
+ FlowNode

###LeafNode

Each *LeafNode* used to layout exactly one Component.
*LeafNodes* are used only internally.

###HorizontalNode and VerticalNode

*HorizontalNode* and *VerticalNode* are used to layout Children horizontally and vertically.

###RectNode
*RectNode* layout children according to fractions (supplied as Rectangle2D).
For example Child added with Constraint

    new Rectangle2D.Double(0, 0, .5, .5);

will occupy top left Corner of target Container.

###GridNode
*GridNode* computes size of each cell according to preferred Size of Children in same row and same column.
Empty cells have always size(0,0).
*GridNode* determines grid Dimensions automatically.

###GridHelper
If you have to create big Formular, this may be challenging work to specify Rectangle for each Component.
Class *GridHelper* is designed to make such work easy.
First, you have to specify Grid Width. 
Second, add each component and specify how much cells should it take (horizontally).


![GridNode Example](https://github.com/andronix3/jnodelayout/blob/master/images/GridNodeSample.jpg)

The above form was created with following code:

    GridHelper gridHelper = new GridHelper(this, "root", 9);

    gridHelper.add(destPackageLabel, 2);
    gridHelper.add(destPackageText, 5);
    gridHelper.add(recursive, 2);

    gridHelper.add(outputDirectoryLabel, 2);
    gridHelper.add(outputDirectoryText, 6);
    gridHelper.add(outputDirectoryButton, 1);

    gridHelper.add(sourceDirectoryLabel, 2);
    gridHelper.add(sourceDirectoryText, 6);
    gridHelper.add(sourceDirectoryButton, 1);

    gridHelper.add(defaultTypeLabel, 2);
    gridHelper.add(defaultTypeText, 5);

    gridHelper.add(go, 2);

