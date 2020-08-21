
## Configuring the projects

Starting with v1.6 you can configure projects in a few seconds by the following steps below through [our manager](DllExport-Manager). 

*Detailed* first configuring looks like:

1. [**Get this**](https://3F.github.io/DllExport/releases/latest/manager/) (~20 Kbytes) into solution folder. Then, just [Click it] *(or [command this](https://github.com/3F/DllExport/wiki/DllExport-Manager#configuring-projects))*
2. Select preferred projects to install and configure what you need.
3. (optional) Define external storage to get [more automation](https://github.com/3F/DllExport/wiki/DllExport-Manager#automation).
4. Click [Apply].

**Now you're ready** to [export](#to-start-export).

Still not sure? See **[Various cases in a few steps (Screencast) 📹](https://www.youtube.com/watch?v=sBWt-KdQtoc)**

To Upgrade Version, use [this command](DllExport-Manager#Updating). Or starting with 1.7-RC you can also use GUI updater. [[?]](https://github.com/3F/DllExport/issues/109#issuecomment-578429645)

## .NET Core

Our **.NET DllExport** is [ready](.Net-Core) for 🗎 [.Net Core](.Net-Core) projects starting with 1.7. [[?]](.Net-Core)

## To start export

* 🗎 [Basic examples for C++ and C#](Examples-Part-1)
* 🗎 [Complex types and Strings ](Examples-Part-2)

To export something just define `DllExport` attribute for your favorite **static** methods. You can also define specific calling convention and custom name.

⚠ // __cdecl is the default calling convention for our .NET DllExport

🧪 Play with [**demo project**](https://github.com/3F/Examples/tree/master/DllExport/BasicExport) (host: unmanaged C++)

### C#

```csharp
[DllExport]
public static void hello() { /* ... */ }
```

```csharp
[DllExport]
public static int apply(IntPtr ptr) => 0;
```

```csharp
[DllExport("Init", CallingConvention.Cdecl)]
[DllExport(CallingConvention.StdCall)]
[DllExport("MyFunc")]
```

### F#

```fsharp
[<DllExport>]
static member hello() = printfn ".NET DllExport"
```

```fsharp
[<DllExport>]
static member apply(ptr: nativeint): int = 0
```

```fsharp
[<DllExport("Init", CallingConvention.Cdecl)>]
[<DllExport(CallingConvention.StdCall)>]
[<DllExport("MyFunc")>]
```

*[Merge](https://github.com/3F/DllExport/wiki/PreProc#alternative-to-assemblyresolve) or provide [FSharp.Core module](https://www.nuget.org/packages/FSharp.Core/)*

### VB.NET

```vbnet
<DllExport>
Public Shared Sub hello()
    ' ...
End Sub
```

```vbnet
<DllExport>
Public Shared Function apply(ByVal ptr As IntPtr) As Integer
    Return 0
End Function
```

```vbnet
<DllExport("Init", CallingConvention.Cdecl)>
<DllExport(CallingConvention.StdCall)>
<DllExport("MyFunc")>
```

## Namespaces

You can configure our tool for any related namespaces in your projects for some additional purpose or just for your convenience in your work.

**It's safe** because the final modified .NET module (.dll or .exe) **will not contain** any links with our libraries.

## About data types

Only primitive/scalar types since this operates under P/Invoke. In any case it will be used through internal marshaling, but non-scalar types may require additional handling as for managed strings.

About **default marshaling** behavior you can read here: https://docs.microsoft.com/en-us/dotnet/framework/interop/default-marshaling-behavior

You can also try to manually use [MarshalAs](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.marshalasattribute) attribute.

However, scalar types in arguments/return value are a more powerful way to control anything. And this is enough to work **with any types** like a pointer to allocated data. Means ~ `IntPtr` instead of `String` etc.

Here you can also find how to use any complex types like structures, or strings: https://www.youtube.com/watch?v=QXMj9-8XJnY (wiki: 🗎 [Complex types and Strings](Examples-Part-2)).

## When Conari can help you

Designed to work with any data from unmanaged memory (including native or binary data from the heap). That's why it can actively help together with .NET DllExport even if you have unmanaged host side to communicate with CLR.

*[[?]](https://github.com/3F/Conari/issues/2) You can even access to complex types like structures without their declaration at all.*

Conari also provides various wrappers for types like unmanaged structures, unmanaged strings, and so on. And this is an dynamic way of doing something with any pe-modules (exe, dll) when CLR is host side.

[https://github.com/3F/Conari](https://github.com/3F/Conari)

In Pre-proc tab you can even integrate Conari inside your final modules (no extra .dlls etc) in "one click": https://github.com/3F/DllExport/wiki/PreProc#conari-support

## Examples

Our examples are waiting for you [ [here](Examples) ]