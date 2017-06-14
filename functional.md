## 仿函数
   仿函数，现在称为`函数对象`，包括了 `functional` 和 `hash_functional`，定义在 [functional.h](https://github.com/Alinshans/MyTinySTL/blob/master/MyTinySTL/functional.h) 中。 <br>
### functional
   * 算术类
      * plus
      * minus
      * multiplies
      * divides
      * modulus
      * negate
      * identity_element
   * 关系运算类
      * equal_to
      * not_equal_to
      * greater
      * less
      * greater_equal
      * less_equal
   * 逻辑运算类
      * logical_and
      * logical_or
      * logical_not
   * 证同、选择、投影
      * identity
      * selectfirst
      * selectsecond
      * projectfirst
      * projectsecond <br>
      
### hash_functional
  `hash_functional` 中的 hash 函数对象用于计算元素的哈希值(在哈希表中的位置)，对一些内置型别和`mystl::string`做了特化处理。