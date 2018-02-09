

中文
===

三个级别的可复用渲染层：

从顶向下：

1层：控件
2层：渲染树。每个控件对应一个渲染树的子树。树上的每个节点对应一个基础图形。
3层：基础图形（primitive）

4层（抽象接口）：
    实现：
        I. Path-based rendering API
        II. Cairo
        III. 等等其他图形绘制API


