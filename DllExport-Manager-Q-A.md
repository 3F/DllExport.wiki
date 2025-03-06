
# DllExport Manager. Q/A

We have finally changed the distribution of our packages starting with 1.6 release.

Now you can use our tool more easily through a lightweight built-in manager for all your amazing things.

## Why we did it ?

Unfortunately, the modern NuGet project no longer meets our needs due to more complex support. *-"[We are not a library, we're tool.](https://github.com/3F/DllExport/issues/38#issuecomment-367452721)"*

## Is this cross-platform solution ?

The manager was based entirely on [hMSBuild](https://github.com/3F/hMSBuild) (built-in +-\> [GetNuTool](https://github.com/3F/GetNuTool)) and relies on [MvsSln](https://github.com/3F/MvsSln) which provides cross-platform support. It is very easy to adapt only basic shell scripts also for Linux etc. But it's not ready yet.

However, the project itself does not yet support other platforms. Because we use our own [assembler](https://github.com/3F/coreclr) which is currently released only for Windows. And other little things that don't allow us to achieve cross-platform yet. Maybe later.

## Does this provide automatic restoring like NuGet ?

**Yes.** You don't need to do anything else after initial setup. It should be restored **automatically** during any build operation by \*default (can be disabled, see [🗎 Restoring package](DllExport-Manager#restoring-package)).

* [Automatic Package Restore. For MSBuild / CI.](https://www.youtube.com/watch?v=sBWt-KdQtoc&t=95s)
* [Automatic Package Restore. For Visual Studio.](https://www.youtube.com/watch?v=sBWt-KdQtoc&t=119s)

## Do I need to have the Powershell or dotnet-cli ?

**No.** Neither Powershell nor dotnet-cli. You don't need this at all.

## Does DllExport support NuGet somehow ?

Most likely yes. But NuGet features are not guaranteed (tl;dr something may not work or not work properly)

## What is or Where is DllExport_Configure.bat ?

DllExport manager from 1.6.x had no default action at all; Starting with 1.7 the default is `-action Configure`. You no longer need to type it manually or have *DllExport_Configure.bat* or like.

## I don't like extra files in my repository. What to do ?

DllExport manager is fully embeddable ~28 KB of basic shell script. You can combine it with other scripts including batch (.bat) or just integrate it into your project files etc. Or get it right before build in any way convenient for you: https://3F.github.io/DllExport/releases/latest/manager/

**You don't need to store anything else** (.dll, .exe,...) in your repository. Don't do this, it's bad practice.

## Where can I see usage ?

* Screencast:
  * [.NET DllExport - Quick start (Configuring, Automatic restoring, Pe-Viewer)](https://www.youtube.com/watch?v=sBWt-KdQtoc)

* *Assets* in the official repository https://github.com/3F/DllExport also relies on this. Either open it in Visual Studio IDE (assets.sln, DllExport.sln) or command like `.\build Debug`
