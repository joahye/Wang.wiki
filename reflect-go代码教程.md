``` go

func main() {  
 user := User{1, "Allen.Wu", 25}

//也就是说明反射可以将“接口类型变量”转换为“反射类型对象”，反射类型指的是reflect.Type和reflect.Value这两种
//TypeOf用来动态获取输入参数接口中的值的类型，如果接口为空则返回nil
//ValueOf用来获取输入参数接口中的数据的值，如果接口为空则返回0
getType := reflect.TypeOf(user)
getValue := reflect.ValueOf(user)

fmt.Println("类型", getType.Name())         //切片或指针是没有类型名称的，只能返回空字符串
fmt.Println("类型", getValue.Type().Name()) //切片或指针是没有类型名称的，只能返回空字符串
fmt.Println("类型", getValue.Type()) 
fmt.Println("值", getValue)                //这里使用getValue.Elem() 报错

//以下方法需要是非指针类型
//field  n. 领域；牧场；旷野；战场；运动场；字段
//这里取出来的 field 对象是 reflect.StructField 类型，但是它没有办法用来取得对应对象上的值
filed, _ := getType.FieldByName("Name")
fmt.Println("字段名: ", filed.Name, "字段类型: ", filed.Type, "字段index: ", filed.Index, "字段大小: ", filed.Offset)
//这里取出来的 val 类型是 reflect.Value，它是一个具体的值，而不是一个可复用的反射对象了
val := getValue.FieldByName("Name")
fmt.Println("值: ", val, "值对应类型: ", val.Type())

fmt.Println("--------我是分隔符----------")
for i := 0; i < getType.NumField(); i++ {
   field := getType.Field(i)
   value := getValue.Field(i)
   fmt.Printf("%s: %v = %+v \n", field.Name, field.Type, value.Interface())
}

// 接口强制类型转换 realValue := value.Interface().(已知的类型)

fmt.Println("--------我是分隔符1----------")
for i := 0; i < getValue.NumField(); i++ {
   v := getValue.Field(i)
   f := getType.Field(i)
   fmt.Printf("%s: %v = %v \n", f.Name, f.Type, v.Interface())
}

fmt.Println("--------我是分隔符2----------")
//注意，参数必须是指针才能修改其值
//如果传入的参数不是指针，而是变量，那么 通过Elem获取原始值对应的对象则直接panic 通过CanSet方法查询是否可以根据元素重新赋值
//指针、map、slice、channel、Array       Elem()类似于对指针做*操作
getPointVale := reflect.ValueOf(&user)
getElem := getPointVale.Elem()
fmt.Println("使用Elem() :", getPointVale.Elem())
fmt.Println("不使用Elem():", getPointVale)
fmt.Println("类型", getPointVale.Type())
fmt.Println("settability of pointer:", getElem.CanSet())
fmt.Println("settability of pointer:", getValue.CanSet())
fmt.Println("settability of pointer:", getPointVale.CanSet())
// 重新赋值
getElem.FieldByName("Id").SetInt(2)
getElem.FieldByName("Name").SetString("Jack.Wu")
getElem.FieldByName("Age").SetInt(22)
fmt.Println("重新赋值后的value :", getPointVale.Elem())

fmt.Println("--------我是分隔符3----------")
// 如何通过反射来进行方法的调用？
// 本来可以用u.ReflectCallFuncXXX直接调用的，但是如果要通过反射，那么首先要将方法注册，也就是MethodByName，然后通过反射调动mv.Call
// 1. 要通过反射来调用起对应的方法，必须要先通过reflect.ValueOf(interface)来获取到reflect.Value，得到“反射类型对象”后才能做下一步处理
valueObj := reflect.ValueOf(user)
// 一定要指定参数为正确的方法名
// 2. 先看看带有参数的调用方法
methodValue := valueObj.MethodByName("ReflectCallFuncHasArgs")
args := []reflect.Value{reflect.ValueOf("Nancy"), reflect.ValueOf(30)}
methodValue.Call(args) //不能使用methodValue.CallSlice(args)
// 3. 再看看无参数的调用方法
methodValue = getPointVale.MethodByName("ReflectCallFuncNoArgs")
args = make([]reflect.Value, 0)
methodValue.Call(args)

//kind用法 针对基础类型
fmt.Println("--------我是分隔符4----------")
test := 0
testValueOf := reflect.ValueOf(test)
testTypeOf := reflect.TypeOf(test)
fmt.Println(testValueOf.IsValid())
fmt.Println(testValueOf.Kind().String())
fmt.Println(testTypeOf.Kind().String())
fmt.Println(getValue.Kind().String())

//len()用法 结合数组使用
fmt.Println("--------我是分隔符5----------")
s := reflect.ValueOf("hello world!")
fmt.Println(s.Len())
for i := 0; i < s.Len(); i++ {
   fmt.Printf("%v \t", string(s.Index(i).Interface().(uint8)))
}



//测试2
user := []int64{1, 2, 4, 5}
getType := reflect.TypeOf(user)
getValue := reflect.ValueOf(user)
fmt.Println("类型", getType.Name())           //结构体
fmt.Println("类型", getValue.Type())          //切片或指针是没有类型名称的，只能返回空字符串
fmt.Println("类型", getValue.Type().Name())   //切片或指针是没有类型名称的，只能返回空字符串
fmt.Println("类型", getValue.Kind().String()) //
}

type User struct {
   Id   int
   Name string
   Age  int
}

func (u User) ReflectCallFuncHasArgs(name string, age int) {
   fmt.Println("ReflectCallFuncHasArgs name: ", name, ", age:", age, "and origal User.Name:", u.Name)
}

func (u *User) ReflectCallFuncNoArgs() {
   fmt.Println("ReflectCallFuncNoArgs", u)
}

```