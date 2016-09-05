
1.new 和 & 创建对象的区别
```
type Demo struct {
	name string
}

func InitWay() {
	way1 := Demo{name: "construct"} //指向类型值
	way2 := new(Demo) //指向Demo指针
	way2.name = "new way"
	way3 := &Demo{} //指向Demo指针
	way3.name = "refer to"
	way4 := &Demo{name: "refer to init"} //指向Demo指针
	fmt.Printf(" way1=%v;\n way2=%v;\n way3=%v;\n way4=%v;\n", way1, way2, way3, way4)
}
输出：
 way1={construct};
 way2=&{new way};
 way3=&{refer to};
 way4=&{refer to init};
解析：
new(Type)
```
