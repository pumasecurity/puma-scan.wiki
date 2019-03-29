# Puma Scan Hunting 

Usage, tips, and tricks for Puma Scan Community.

## .NET Core

Scanning .NET Core applications can be accomplished via the command line by running the following commands against a .NET Core .csproj file:

1) Install the Puma.Security.Rules package into each project that requires analysis:

```
dotnet add package Puma.Security.Rules
```

2) Clean and Build The Project

  - Build the project using the file logger to write warnings to a file for post processing. The example below writes warnings to a warnings.log file in the current directory.

  ```
  dotnet clean
  dotnet build "/flp:logfile=./build.log;verbosity=normal" "/flp1:logfile=./errors.log;errorsonly" "/flp2:logfile=./warnings.log;warningsonly" API.csproj 
  ```

3) Parse Puma Warnings

  - Run the Puma Parser shipped with the NuGet package to filter the results down to only Puma Scan warnings (SEC###):

  ```
  dotnet ~/.nuget/packages/puma.security.rules/2.1.0/tools/parser/Puma.Security.Parser.dll -w . -f warnings.log -o puma.log
  ```

4) Post Processing

Use the MSBuild parser in your favorite Continuous Integration tool to parse the puma.log file and store the security results with the build.