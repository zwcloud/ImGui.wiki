Threre is four levels of rendering layers from top to base:

* Layer 1: __control__
* Layer 2: __render tree__. Each control corresponds with a sub-tree in the render tree. Each node on the render tree corresponds to a primitive.
* Layer 3: __primitive__. The minimal abstract rendering unit: line-segments, rectangles, triangles, circles, polygon, ployline, arcs, bezier-curves, quadratic-curves and so on.
* Layer 4: __low-level interface__
    Possible implementations:

    * [built-in] Path-based rendering API on top of OpenGL
    * cairo
    * other platform specific rendering API like Direct2D and Quartz

中文
===

三个级别的可复用渲染层：

从顶向下：

* 1层：控件
* 2层：渲染树。每个控件对应一个渲染树的子树。树上的每个节点对应一个基础图形。
* 3层：基础图形（primitive）
* 4层（接口）：
    实现：
        I. Path-based rendering API on top of OpenGL
        II. Cairo
        III. 等等其他图形绘制API


