
## Pre-processing

[![](resources/img/PreProc-PostProc.png)](https://twitter.com/GitHub3F/status/1258466768034631680)

> Some manipulation for modules together with .NET DllExport tool is not a rare question as we can see. [[?]](https://ko-fi.com/Blog/Post/ILMerge---Conari---Debug-information---DllExport-=-O5O61MV8A)

### Predefined features

#### Conari support

Easiest access to *unmanaged* things through integration with [Conari](https://github.com/3F/Conari) in "one click". 

There are no more any possible problems with loading the assembly and resolving its types:
https://github.com/3F/Conari/issues/11#issuecomment-625436847

* https://github.com/3F/Conari

#### ILMerge & ILRepack support

* ILRepack: https://github.com/gluck/il-repack
* ILMerge: https://github.com/dotnet/ILMerge

### Manual configuring (msbuild)

Example: https://github.com/3F/DllExport/issues/40#issuecomment-593147220

```xml
  <!-- For .NET DllExport 1.7 and newer -->

  <Target Name="Merging" BeforeTargets="DllExportMod">
    <Copy SourceFiles="$(DllExportMetaLibFullPath)" 
          DestinationFolder="$(TargetDir)" 
          SkipUnchangedFiles="true" 
          OverwriteReadOnlyFiles="true" />

    <Exec Command="$(ILMergeConsolePath) Conari.dll $(TargetFileName) /out:$(TargetFileName) /ndebug"
          WorkingDirectory="$(TargetDir)"
          ContinueOnError="true" />
    
    <Delete Files="$(TargetDir)$(DllExportMetaLibName)" ContinueOnError="true" />  
  </Target>

  <ItemGroup>
    <PackageReference Include="Conari" Version="1.5.0" />
    <PackageReference Include="ilmerge" Version="3.0.29" />
  </ItemGroup>
```

### Alternative to AssemblyResolve

*AssemblyResolve* is one of the possible solutions to problems when you get an `FileNotFoundException` and related, for example:

* [System.IO.FileLoadException: Could not resolve assemble "System.Text.Json ...](https://github.com/3F/DllExport/issues/247)
* https://github.com/3F/DllExport/issues/154
* https://github.com/3F/DllExport/issues/156
* https://github.com/3F/Conari/issues/11

Pre-processing with *ILMerge* or *ILRepack* is another way to achieve the same result without additional programming at all.

Same for [Conari](#conari-support)