**Start with:**

[`DllExport`](https://3F.github.io/DllExport/releases/latest/manager/)` -action Configure`

> *[How to (Screencast)](https://www.youtube.com/watch?v=sBWt-KdQtoc)*

~ ~ ~ --- ~ ~ ~


## Configuring the projects

Since v1.6 provides [new manager](DllExport-Manager), you can configure your projects in a few seconds by the following steps below. For example:

1. Get [DllExport.bat](https://3F.github.io/DllExport/releases/latest/manager/) into solution folder.
2. Use command [`-action Configure`](https://github.com/3F/DllExport/wiki/DllExport-Manager#configuring-projects) 
    * Or just click [DllExport_Configure.bat](https://github.com/3F/DllExport/releases/latest) if you can't above.
3. Select some available projects for install operation, then configure this as you need.
4. (optional) Define storage for your settings to get [more automation](https://github.com/3F/DllExport/wiki/DllExport-Manager#automation).
4. Click [Apply].

Now you're ready to provide exported-functions for unmanaged environments from your managed .NET projects.

## To start export

* [Basic examples for C++ and C#](Examples-Part-1).

For creating your first function: Just define `DllExport` attribute for your favorite **static** methods.

For example:

```csharp
[DllExport]
public static void hello() { }
```

```csharp
[DllExport]
public static int hello(IntPtr ptr)
{
    return 0;
}
```

You can also define specific calling convention and custom name:

```csharp
[DllExport("Init", CallingConvention.Cdecl)]
// __cdecl is the default calling convention for our library as and for C and C++ programs
[DllExport(CallingConvention.StdCall)]
[DllExport("MyFunc")]
```


## About data types

Since this operates under PInvoke, you should try to use only primitive/scalar types. It will be used anyway through internal marshaling, however, non-scalar types can require additional handling like for managed strings.

Thus, you need only scalar types in arguments/return value for your happy using. Use pointer to allocated data for any complex types if you need. For example, `IntPtr` instead of `String`.

Here, you can also find how to use any structures and strings: https://www.youtube.com/watch?v=QXMj9-8XJnY ([Complex types and Strings](Examples-Part-2)).

**Related:**

* [Examples Part-1](Examples-Part-1)
* **[Examples Part-2](Examples-Part-2)**
* [Conari](https://github.com/3F/Conari)


## When Conari can help you

> Conari, to me, looks like a dynamic way of doing calling c++ libraries

It was developed for work with any data from unmanaged memory (including native or binary data from the heap) so it can help together with DllExport i.e. even if you have unmanaged host side that will communicate with CLR. *You can even access to complex types like structures without their declaration at all.*

It also contains different wrappers for types like unmanaged structures, unmanaged strings, and so on. See related screencasts.

But yes, the main features is an dynamic way of doing something with any pe-modules (exe, dll) when CLR is host side.

* https://github.com/3F/Conari
