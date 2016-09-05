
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