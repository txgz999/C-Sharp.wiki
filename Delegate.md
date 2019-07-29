### Delegate and Event

Delegate is a type that represents a method (either a static method or an instance method) of certain signature, similar to the class types that represent objects. Delegate is the C# way to passing methods around.
```C#
// define a delegate
public delegate int MyFunc();

// define a class that contains a method that matches with the signature 
// defined in the delegate MyFunc
public class MyClass {
  public int A { get; set; }
  public MyClass(int a) { A = a; }
  public int GetValue() { return A; }
}

// Now observe how method can be passed through delegate instance
class Program {
  static void Main(string[] args) {
    var o = new MyClass(23);
    var mf = new MyFunc(o.GetValue); // can be simplified as var mf = o.GetValue;
    Test(mf);
  }

  static void Test(MyFunc f) {
    Console.WriteLine(f()); // f() can be written as f.Invoke()
  }
}
```

Notice that one delegate can represent not only one but several methods of the same signature. When we invoke that delegate instance, each method would be called. But if the delegate returns a value, then it returns the value returns by the last method.
```C#
public delegate void MyFunc();

public class MyClass {
  public int A { get; set; }
  public MyClass(int a) { A = a; }
  public void WriteValue() { Console.WriteLine(A); }
  public void WriteDoubleValue() { Console.WriteLine(2*A); }
}

class Program {
  static void Main(string[] args) {
    var o = new MyClass(23);
    var mf = o.WriteValue;
    mf += o.WriteDoubleValue;
    mf();
  }
}
```

There can be several parties involved in using a delegate instance:
* a class that creates a delegate instance, or holds a delegate field
* a class that holds certain method
* a class that wraps that method and add to the delegate instance
* a class that invokes the delegate

A common situation involves two parties (1+4, 2+3):
* a class that holds a delegate field, and invokes it at proper time
* a class that holds a method, and wraps that method and add to the delegate instance 
In this situation, we call the first party a publisher, and the second party a subscriber. Therefore delegate is essential in implementing observable pattern in .NET.
```C#
public delegate void MyFunc();

public class MyPublisher {
  public MyFunc mf;
  public void Test() {
    for (var i=0; i<10; i++) {
        if (i>5) { if (mf!=null) mf(); } 
    } 
  }
}

class Program {
  static void Main(string[] args) {
    var p = new MyPublisher();
    p.mf += WriteValue;
    p.Test();
  }

  public static void WriteValue() { Console.WriteLine(1); }
}
```

There is one little potential problem here: the subscriber implemented in this way has too much power over the delegate instance that belongs to the publisher, for instance it can call
```C#
p.mf = null;
```
We want to limit the power to the subscriber: allow it to only add/remove method wrapper, that is the reason we wan to use the word `event`, since this keyword describes the context of this common need: the publisher has right to raise an event, and the subscriber has right to listen and act when that event happens.
```C#
public event MyFunc mf;
```
For more details, see the discussion [Is keyword 'event' optional in C#?](https://stackoverflow.com/questions/711732/) and https://csharpindepth.com/Articles/Events, as well as https://www.tutorialsteacher.com/csharp/csharp-event which states that

> An event is nothing but an encapsulated delegate.

Event arises often in UI, e.g. button click is an event. Therefore it is not surprise that the Button class that the following field:
```C#
public event EventHandler Click;
```
where EventHandler is a delegate type:
```C#
public delegate void EventHandler(object sender, EventArgs e);
```
we can consider the event keyword is a restriction of usage (a modifier?) applied to a delegate instance.

Some commonly used or popular delegate types:
* EventHandler
* Action
* Func
* Predicate
```C#
public delegate void Action();
public delegate void Action<in T>(T obj);
public delegate void Action<in T1, in T2>(T1 arg1, T2 arg2);
public delegate TResult Func<out TResult>();
public delegate TResult Func<in T, out TResult>(T arg);
public delegate bool Predicate<in T>(T obj);
```
Notice when we define a delegate type or a method, the number of parameters is fixed. Therefore in order for Action/Func to accept different number of parameters, we need to define multiple time. Even after we do that, we still can not have an Action/Func that accept any number of parameters. The maximum number of parameters they take are 16.

There are 3 ways to instantiate a delegate instance
```C#
static void Main(string[] args) {
  Action<string> f1 = Print; // associated with a named method (C# 1.0)
  Action<string> f2 = delegate(string s) { Console.WriteLine(s); }; // associated with an anonymous method (C# 2.0)
  Action<string> f3 = (string s) => { Console.WriteLine(s); }; // associated with a lambda expression (C# 3.0)
```
```C#
public static void Print(string s) { Console.WriteLine(s); }
```

There are two ways to use the delegate keyword:
* create delegate instance
* create anonymous method (the signature of anonymous method is specified by the delegate type, it is not possible to assign anonymous method to an implicitly-typed variable).
```C#
  var f2 = delegate(string s) { Console.WriteLine(s); }; // bad
```

More more details, see https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/delegate.


### Delegate
The Programming C# book has a good explanation to delegate. The president of the country may not attend some ceremony at some other country, but he may send a representative to represent him to go there and perform the things he supposes to do.

Beside the delegate type definition, there are three classes involved:
1. class that defines a method (to be wrapped in the delegate). Consider this is that representative
2. class that create a delegate (using an object of type defined in 1). Consider this is the country or president
3. class that invokes the delegate. Consider this is the other country

Delegate is more flexible than interface:
* no requirement to the method name
* no need to specify the association between the delegate and class at class level: just think any one can be the representative to the president, and meanwhile no one can always claim to be his representative

When you create a delegate, what you passed is not just a method. What is really passed is an object of a type that has a method wrapped in the delegate. Use the `Target` property to fetch the type, just like you can cast an interface variable to a class.

```C#
public delegate void MyDelegate();
```
```C#
public class MyImplementation {
  public string Name { get; set; }
  public void Print() {
    HttpContext.Current.Response.Write(Name);
  }
}
```
```C#
public static class MyCreator {
  public static MyDelegate Get() {
    MyImplementation m = new MyImplementation();
    m.Name = "wqwqwq";
    return new MyDelegate(m.Print);
  }
}
```
```C#
public partial class _Default : Page {
  protected void Page_Load(object sender, EventArgs e) {
    MyDelegate d = MyCreator.Get();
    var m = d.Target as MyImplementation;
    m.Name = "12345";
    d();
  }
}
```

Delegate allows us to pass a method with the owner object (called target object) among objects.