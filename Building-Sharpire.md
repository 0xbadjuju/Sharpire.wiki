###  MSBuild

The simplest way to build Sharpire is via msbuild. This is included as part of the .Net Framework. Included in the repository is an MSBuild script which will by default build all solution targets. 

On Windows 10 the project can be easily build with the following command:

> C:\Users\badjuju\Documents\GitHub\Sharpire>C:\Windows\Microsoft.NET\Framework64\v4.0.30319\msbuild.exe MSBuild.xml

It is also possible to selectively build a single target:

> C:\Users\badjuju\Documents\GitHub\Sharpire>C:\Windows\Microsoft.NET\Framework64\v4.0.30319\msbuild.exe Sharpire.csproj /p:Platform="Any CPU" /p:Configuration="CompileTimeSettings" 