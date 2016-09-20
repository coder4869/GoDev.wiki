
### 1.new 和 &Type{} 创建对象的区别
```
type Demo struct {
	name string
}

func InitWay() {
	way1 := Demo{name: "value"} //指向类型值
	way2 := new(Demo) //指向Demo指针
	way2.name = "new nil"
	way3 := &Demo{} //指向Demo指针
	way3.name = "{} init with nil"
	way4 := &Demo{name: "{} init with value"} //指向Demo指针
	fmt.Printf(" way1=%v;\n way2=%v;\n way3=%v;\n way4=%v;\n", way1, way2, way3, way4)
}
输出：
 way1={value};
 way2=&{new nil};
 way3=&{{} init with nil};
 way4=&{{} init with value};
解析：
  1.new(Type)≡&Type{} 两种语法都分配了一个Type类型的空值，同时返回一个指向该值的指针。
  2.有些Type不可以用{}初始化，但可以用new来创建。
  3.用{}可以创建时进行初始化赋值操作。
```

### 2.参数传递
```
参数传递方式：传值、传指针等
1.传值：值会被复制一次，资源消耗与类型和方式有关。如bool/数值为1～8字节；go中数组按值传递，
在C/C++中传引用；字符串大概为8(32bit)或16(64bit)字节，如果用+=修改传递的字符串，消耗会比较大；
2.传指针和引用：传递的是指针，消耗小。指针成本为4(32bit)或8(64bit)字节。
如通道、函数、方法、映射和切片是用的引用；切片的传递和普通字符串成本差不多；

注：go语言没有(C/C++中的)->解引用操作符。.（点）操作符(能自动解引用)适用于大多数场景。若不满足时，
可用*操作符显示解引用。
显示示例：(*structInstance).var1 = value1; 通常调用 structInstance.var1 = value1;
```

### 3.常识
```
1.引用没有特殊用法，像值一样；指针可以指向引用，只对切片有用。
2.若用变量保存一个函数，变量得到的实际是函数的引用。
```

### 4.数组
```
1.数组创建后长度固定且不可修改。创建(默认初始化为对应0值)方式：
    [length]Type
    [N]Type{value1, ..., valueN}
    [...]Type{value1, ..., valueN}  //自动计算长度
```

