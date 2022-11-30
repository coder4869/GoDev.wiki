
### 1.new 和 &Type{} 创建对象的区别
```
  1.new(Type)≡&Type{} 两种语法都分配了一个Type类型的空值，同时返回一个指向该值的指针。
  2.有些Type不可以用{}初始化，但可以用new来创建。
  3.用{}可以创建时进行初始化赋值操作。
  4.make(map[KeyType]ValueType) 和 map[KeyType]ValueType{}是等价的
```

### 2.参数传递
```
参数传递方式：传值、传指针等
1.传值：值会被复制一次，资源消耗与类型和方式有关。如bool/数值为1～8字节；go中数组按值传递，
在C/C++中传引用；字符串大概为8(32bit)或16(64bit)字节，如果用+=修改传递的字符串，消耗会比较大；
2.传指针和引用：传递的是指针，消耗小。指针成本为4(32bit)或8(64bit)字节。
如通道、函数、方法、映射和切片是用的引用；切片的传递成本12(32bit)或16(64bit)字节；

注：go语言没有(C/C++中的)->解引用操作符。.（点）操作符(能自动解引用)适用大多数场景。若不满足时，
可用*操作符显示解引用。
显示示例：(*structInstance).var1 = value1; 通常调用 structInstance.var1 = value1;
```

### 3.常识
```
1.引用没有特殊用法，像值一样；指针可以指向引用，只对切片有用。
2.若用变量保存一个函数，变量得到的实际是函数的引用。
3.make()用于创建切片、映射、通道。创建切片时，自动创建隐藏的数组(初始化为零值)，并返回数组引用。
4.range遍历集合，如map，array等。用法 for key, value := range 集合 { ... ... }
```

### 4.数组与切片
```
1.数组创建后长度固定且不可修改。创建(默认初始化为对应零值)方式：
    [length]Type
    [N]Type{value1, ..., valueN}
    [...]Type{value1, ..., valueN}  //自动计算长度
2.go标准库中公开函数使用的都是切片，而非数组。切片操作：
创建：  make([]Type, length, capablity);    make([]Type, length); 
       []Type{value1, ..., valueN};        []Type{}≡make([]Type, 0);
获取元素： s[n] - 第n项元素;                  s[n:m] - 第n项到第m-1项元素;  
          s[n:] - 第n项到第len(s)-1项元素;    s[:m] - 第0项到第m-1项元素;
          s[:] - 第0项到第len(s)-1项元素;     s[:cap(s)] - 增加切片长度到其容量
长度<=容量，即：len(s)<=cap(s)。追加元素可用append()方法。
3.用append()追加切片：
    append(s1, "v1", "v2") - 加元素值，可多个
    append(s1, s2...) - s1加切片s2的值为后续项，切片形式参见第二条，其中...必须有。
4.用copy(s1,s2)复制切片(返回切片位置)：
    将s2复制到s1，如果s1长度不够，多余的项将被忽略。s1与s2必须同类型(例外情况：
    s1为[]byte，s2可以是[]byte或字符串。) 增加长度至容量：s=s[:cap(s)]
func InsertStringSlice(slice, insertion []string, index int) []string {
    return append(slice[:index], append(insertion, slice[index:]...)...)
}
func RemoveStringSlice(slice []string, start, end int) []string {
    return append(slice[:start], slice[:end]...)
}
5.标准库sort包排序：
    支持整型、浮点型、字符串类型的切片。功能有：排序、是否有序、查找。
    sort.Strings(slice)区分大小写，sort.Sort(slice)可排序任何实现了sort.Interface接口中
定义了的方法的类型。sort.Search()使用二分搜索算法，时间复杂度为log2n。
6.strings.EqualFold()不区分大小写
```

### 5.映射(map, 别名：散列映射、散列表、无序映射、字典、关联数组等)
```
    1.go中，map容量只受机器内存限制; 键支持==和!=操作; 切片、数组、结构体等不能作为键。
    2.操作：
赋值：m[k]=v; 删值：delete(m,k); 取值(k不存在,则v为0)：v:=m[k]; v,found=m[k]; 取长度：len(m)
采用v:=m[k]的方式，若k存在，且v的值为0时，会出现错误，但用v,found=m[k];便可避免这个问题，因为
found表示map中是否存在这一k，采用v,found=m[k];和range遍历获取元素值具有同样效果。
    3.同一map中，键必须为同一类型，值也是，但键和值的类型可以不一样。可以用接口(interface{})
实现值类型不同目的，但值要满足接口定义，空接口可以使值为任意类型。取值时要获取接口的实际类型。
数组和切片中，键的类型是int。
    4.创建(映射会自动增加内存以适配数据)：
make(map[KeyType]ValueType, initialCapacity);          make(map[KeyType]ValueType) 
map[KeyType]ValueType{key1:value1, ..., keyN:valueN};  map[KeyType]ValueType{}
    较大的map，指定合适的容量可以提高性能。
    5.特殊示例：
    type Point struct { x, y, z int}
    func (point Point)String() string {
        return fmt.Sprintf("(%d, %d, %d)", point.x, point.y, point.z)
    }
    demo := make(map[*Point]String, 3)
    demo[&Point(1,2,3)]="A"; demo[&Point(1,2,3)]="B"; demo[&Point(1,2,3)]="C";
    fmt.Println(demo)
    6.顺序遍历：创建一个切片-->将键值放到切片中-->对切片排序-->依切片中Key的顺序从map取值
    7.映射反转：
    若映射的值都唯一，且映射的键支持值的类型，则反转容易。调换键和值的位置即可。若值不唯一，
为避免反转后，只有一个不唯一的值的键被保存，可以创建多值映射。如：
map[string]int反转为map[int][]string

```