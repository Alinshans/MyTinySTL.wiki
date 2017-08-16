## 配置器
   包括了 `allocator` 和 `constructor`，分别定义在 [allocator.h](https://github.com/Alinshans/MyTinySTL/blob/master/MyTinySTL/allocator.h) 和 [construct.h](https://github.com/Alinshans/MyTinySTL/blob/master/MyTinySTL/construct.h) 中。<br>
   `allocator` 负责空间的配置与回收，定义了一个类 `mystl::alloc` 用于管理内存，定义在 [alloc.h](https://github.com/Alinshans/MyTinySTL/blob/master/MyTinySTL/alloc.h) 。<br>
   `constructor` 负责对象的构造与析构，对应两个全局函数： `construct` 和 `destroy`。<br>