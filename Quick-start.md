
## Configuring the projects

Starting with v1.6 you can configure your projects in a few seconds by the following steps below through [new manager](DllExport-Manager). 

Detailed first configuring looks like:

1. [**Get this**](https://3F.github.io/DllExport/releases/latest/manager/) (~19 Kbytes) into solution folder. Then, just [Click it] *(or [command this](https://github.com/3F/DllExport/wiki/DllExport-Manager#configuring-projects))*
2. Select preferred projects to install and configure as you need.
3. (optional) Define storage for your settings to get [more automation](https://github.com/3F/DllExport/wiki/DllExport-Manager#automation).
4. Click [Apply].

**Now you're ready** to [export](#to-start-export).

Still not sure? See **[Various cases in a few steps (Screencast) 📹](https://www.youtube.com/watch?v=sBWt-KdQtoc)**

[![](https://raw.githubusercontent.com/3F/DllExport/master/Resources/img/DllExport_Wizard_overview_screen.jpg)](https://www.youtube.com/watch?v=sBWt-KdQtoc)

To Upgrade Version, use [this command](DllExport-Manager#Updating). Or starting with 1.7-RC you can also use GUI updater. [[?]](https://github.com/3F/DllExport/issues/109#issuecomment-578429645)

## To start export

* 🗎 [Basic examples for C++ and C#](Examples-Part-1).

To create first exported function, just define `DllExport` attribute for your favorite **static** methods.

For example:

### C#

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

### VB.NET

```vbnet
<DllExport>
Public Shared Sub hello()
    ' ...
End Sub
```

```vbnet
<DllExport>
Public Shared Function hello(ByVal ptr As IntPtr) As Integer
    Return 0
End Function
```

You can also define specific calling convention and custom name:

```vbnet
<DllExport("Init", CallingConvention.Cdecl)>
' __cdecl is the default calling convention for our library as and for C and C++ programs
<DllExport(CallingConvention.StdCall)>
<DllExport("MyFunc")>
```

See also [**complete** examples](https://github.com/3F/DllExport/wiki/Examples#complete-examples), like 🗎 [Basic communication with managed .NET libraries from unmanaged native C++](https://github.com/3F/Examples/tree/master/DllExport/BasicExport)

## Namespaces

You can configure our tool for any related namespaces in your projects for some additional purpose or just for your convenience in your work.

**It's safe** because the final modified .net module (.dll or .exe) **will not contain** any links with our libraries.

The most standardized namespace is `System.Runtime.InteropServices`. However, we recommend to isolate this within the individual project for future incompatible modification from Microsoft.

## About data types

Since this operates under PInvoke, you should try to use only primitive/scalar types. It will be used anyway through internal marshaling, however, non-scalar types can require additional handling like for managed strings.

About **default marshaling** behavior you can read here:
* https://docs.microsoft.com/en-us/dotnet/framework/interop/default-marshaling-behavior

So you can try to use [MarshalAsAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.marshalasattribute), e.g.: `[MarshalAs(UnmanagedType...`. Or try to use only **scalar types** in arguments/return value for your happy using. It's more powerful way to control anything. And it's enough for work **with any types**, like:

* Pointer to allocated data for any complex types if you need. ~ `IntPtr` instead of `String`.

Here, you can also find how to use any structures and strings: https://www.youtube.com/watch?v=QXMj9-8XJnY (wiki: 🗎 [Complex types and Strings](Examples-Part-2)).

**Related:**

* [Examples Part-1](Examples-Part-1)
* **[Examples Part-2](Examples-Part-2)**
* [Conari](https://github.com/3F/Conari)

## When Conari can help you

> ... Conari, to me, looks like a dynamic way of doing calling c++ libraries

It was developed for work with any data from unmanaged memory (including native or binary data from the heap) so it can help together with DllExport i.e. even if you have unmanaged host side that will communicate with CLR. *You can even access to complex types like structures without their declaration at all.*

It also contains different wrappers for types like unmanaged structures, unmanaged strings, and so on. See related screencasts.

This is an dynamic way of doing something with any pe-modules (exe, dll) when CLR is host side.

* https://github.com/3F/Conari

## .NET Core based projects

Our **.NET DllExport** is almost ready for .NET Core. You can test it starting from **1.7** *beta* releases: [https://twitter.com/GitHub3F/status/1191459430883311616](https://twitter.com/GitHub3F/status/1191459430883311616)

## Examples

* Our examples are waiting you, here: [ [Examples](Examples) ]