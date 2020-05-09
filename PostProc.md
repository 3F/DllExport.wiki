
## Post-processing

[![](resources/img/PreProc-PostProc.png)](https://twitter.com/GitHub3F/status/1258466768034631680)

Provides options for more diverse integration between your projects and our tool.

Continues direction of the [Pre-processing](PreProc). 
* Related news: [ [21 April](https://ko-fi.com/Blog/Post/ILMerge---Conari---Debug-information---DllExport-=-O5O61MV8A) ] > [ [ 1 May](https://ko-fi.com/post/A-new-Post-Proc-feature-based-on-MvsSln-is-almos-O4O51O2FL) ] > [ [8 May](https://ko-fi.com/post/-NET-DllExport-1-7-1--PrePost-processing-Con-U7U01OX03) ]
* Related PR discussion: [#148](https://github.com/3F/DllExport/pull/148)


### Predefined features

#### Modified modules and files for dependent projects

[Original issue](https://github.com/3F/DllExport/issues/144).

* Choose what data you want to have in output directories of projects that depend on the projects where DllExport is processed.

* Chose `++` to add sequential referencing support through other projects, i.e.:

```
ProjectC -> ProjectA + ProjectB
ProjectB -> ProjectA
+
ProjectC -> ProjectB -> ProjectA
```

### Manual configuring (msbuild)

1. Define `DllExportProcEnv` property:

Format: $(SolutionPath);$(MSBuildThisFileFullPath);...populated property names...;....

For example:

```xml
<PropertyGroup>
  <DllExportProcEnv>
    $(SolutionPath);$(MSBuildThisFileFullPath);
    TargetDir;
    AssemblyName;
    TargetPath;
    ...
  </DllExportProcEnv>
</PropertyGroup>
```

2. Add callable target, named as `DllExportPostProc`:

```xml
<Target Name="DllExportPostProc">

    <!-- Now you can access the following properties and items:
    
    $(DllExport)     - version
    $(DllExportSln)  - full path to .sln which controls current project
    $(DllExportPrj)  - full path to current project where processed .NET DllExport
    
    @(DllExportDirX64)    - $(TargetDir)x64\*.*
    @(DllExportDirX86)    - $(TargetDir)x86\*.*
    @(DllExportDirBefore) - $(TargetDir)Before\*.*
    @(DllExportDirAfter)  - $(TargetDir)After\*.*
    
    @(DllExportDependents + populated property name) 
       - each populated properties from DllExportProcEnv, 
          e.g. DllExportDependentsTargetDir
       
    @(DllExportDependencies + populated property name) 
      - each populated properties from DllExportProcEnv, 
          e.g. DllExportDependenciesTargetDir

    @(DllExportSeqDependents + populated property name) 
       - each populated properties from DllExportProcEnv, 
          e.g. DllExportSeqDependentsTargetDir
      
    -->

</Target>
```
3. Extend this if you need, for example:

```xml
<Target Name="DllExportPostProc">
  <!-- ... -->
</Target>

<Target AfterTargets="DllExportPostProc" Name="ExtForPostProc"
        Outputs="%(DllExportDependentsTargetDir.Identity)">

    <Copy SourceFiles="@(DllExportDirX64)" 
          DestinationFolder="%(DllExportDependentsTargetDir.Identity)x64\" />

</Target>
```