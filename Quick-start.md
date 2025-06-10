
Configure projects in seconds through [**DllExport manager**](DllExport-Manager). 

Set it up like (once! you [**don't**](DllExport-Manager-Q-A#do-i-need-to-configure-every-time-when-build-is-started-) have to do this every time):

1. [**Get this**](https://3F.github.io/DllExport/releases/latest/manager/) (~28 Kbytes) into solution folder. Then [Click it] *(or [command this](DllExport-Manager#configuring-projects))*
2. Select preferred projects to install and configure what you need.
3. (optional) Define external storage to get [more automation](DllExport-Manager#automation).
4. Click [Apply].

Now you're **ready** to [export](#to-start-export).

Still not sure? See **[Various cases in a few steps (Screencast) 📹](https://www.youtube.com/watch?v=sBWt-KdQtoc)**

## .NET Core

**.NET DllExport** is ready for 🗎 [.Net Core](.Net-Core) projects starting with 1.7

## To start export

To export something just add `[DllExport]` attribute for any **static** methods your want to export. You can also override the calling convention and specify a custom function name if you need.

⚠ // **Cdecl** is the default calling convention for [.NET DllExport](https://github.com/3F/DllExport)

🧪 Play with [**demo project**](https://github.com/3F/Examples/tree/master/DllExport/BasicExport) (native C++). More examples are waiting for you [**here**](Examples)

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
[DllExport("Init", CallingConvention.StdCall)]
[DllExport(CallingConvention.StdCall)]
[DllExport("MyFunc")] // Cdecl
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
[<DllExport("Init", CallingConvention.StdCall)>]
[<DllExport(CallingConvention.StdCall)>]
[<DllExport("MyFunc")>] // Cdecl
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
<DllExport("Init", CallingConvention.StdCall)>
<DllExport(CallingConvention.StdCall)>
<DllExport("MyFunc")> ' Cdecl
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

## Conari

.NET DllExport relies partly on [Conari](https://github.com/3F/Conari) which helps to work with any data from unmanaged memory (including native or binary data from the heap) and even accessing to complex types like structures without their declaration at all.

But Conari can also help for both cases when you have managed and unmanaged host side to communicate between.

For example,

[`[⏯]`](https://github.com/3F/DllExport/blob/master/src/DllExport/assets/NetfxAsset/Basic.cs)

```csharp
[DllExport] // DllExportModifiedClassLibrary.dll
public static IntPtr callme(TCharPtr str, IntPtr structure)
{
    if(str != "Hello world!") return IntPtr.Zero;

    structure.Native().f<int>("x", "y").build(out dynamic v);
    if(v.x > v.y)
    {
        structure.Access().write<int>(8);
    }
    return new NativeArray<int>(-1, v.x, 1, v.y);
}
```

[`[⏯]`](https://github.com/3F/DllExport/blob/master/src/DllExport/UnitedTest/NetfxAssetBasicTest.cs)

```csharp
... // host side via C/C++, Java, Rust, Python, ... or even same dotnet C#
using NativeString<TCharPtr> ns = new("Hello world!");
using NativeStruct<Arg> nstruct = new(new Arg() { x = 7, y = 5 });

using dynamic l = new ConariX("DllExportModifiedClassLibrary.dll");
IntPtr ptr = l.callme<IntPtr>(ns, nstruct);

using NativeArray<int> nr = new(4, ptr); // (nstruct.Data.x == 8) != (nr[1] == 7)
```

In [Pre-processing] tab you can optionally integrate Conari inside your final modules (no extra .dlls etc): https://github.com/3F/DllExport/wiki/PreProc#conari-support
