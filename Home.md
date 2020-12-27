# 12月20日 Mock测试
```
Class c = mock(Class.class)
when(c.xxx()).thenReturn(xxx);
```

对于无返回值的函数，可以使用 doReturn(...).when(...).methodCall获得效果
如果想在调用某些无返回值函数的时候抛出异常，可以使用doThrow

Mockito 会跟踪mock对象里面所有的方法和变量，所以可以验证函数在传入特定参数时是否被调用，这种称为行为测试，行为测试不会检查函数返回值，而是检查在传入正确参数时候函数是否被调用
```
import static org.mockito.Mockito.*;

@Test
public void testVerify()  {
        // 创建并配置 mock 对象
        MyClass test = Mockito.mock(MyClass.class);
        when(test.getUniqueId()).thenReturn(43);

        // 调用mock对象里面的方法并传入参数为12
        test.testing(12);
        test.getUniqueId();
        test.getUniqueId();

        // 查看在传入参数为12的时候方法是否被调用
        verify(test).testing(Matchers.eq(12));

        // 方法是否被调用两次
        verify(test, times(2)).getUniqueId();

        // 其他用来验证函数是否被调用的方法
        verify(mock, never()).someMethod("never called");
        verify(mock, atLeastOnce()).someMethod("called at least once");
        verify(mock, atLeast(2)).someMethod("called at least twice");
        verify(mock, times(5)).someMethod("called five times");
        verify(mock, atMost(3)).someMethod("called at most 3 times");
}
```

@Spy或者spy()方法可以被用来封装java 对象，被封装后，除非特殊声明（打桩stub），否则都会真正的调用对象里面的每一个方法


@InjectMocks 注解来创建对象，它会根据类型来注入对象里面的成员方法和变量


ArgumentCaptor类允许我们在verification期间访问方法的参数，得到方法的参数后可以使用它进行测试。
```
@Captor private ArgumentCaptor<T> captor
public final void test6() {
List asList = Arrays.asList("someElement_test", "someElement");
final List mockList = mock(List.class);
mockedList.addAll(asList);

verify(mockedList).addAll(captor.capture);
final List capturedArgument = (List)captor.getValue();
Assert.asserTrue(capturedArgument.contains("someElement"));
}
```
通过capture捕获参数。这个方法一定要在verification内部使用。在内部方法会注册一个特别的实现--ArgumentMatcher。这个参数 matcher 存储这参数值，以便你可以在后面使用assertions

Mockito也有一定限制，下面三种类型不能够被测试
final classes
anonymous classes（匿名函数）
primitive types 原始类型 int Integer 之类

因为Mockito不能够mock静态方法，因此可以使用Powermock
