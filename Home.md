Welcome to the altcode.dixon wiki!

# Simple HOW-TO guide

In a set-up stage that doesn't need to get run often (except every time on a clean CI VM), copy FxCop from under Visual Studio to some (`.gitignore`d) location within your project.  Then copy the `Rules` folder from the Dixon NuGet package into the `Rules` folder in the FxCop copy.

Then when running FxCop, use the copy as your executable.

## Fake build example

### Set-up stage
I've used a dummy .csproj to install locally tooling packages that aren't `dotnet tool` items (things like unit test console runners for .net Framework, or PowerShell modules such as Pester) 
```
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <TargetFramework>net47</TargetFramework>
  </PropertyGroup>

  <ItemGroup>
    <None Remove="*.*" />
  </ItemGroup>

  <ItemGroup>
    <PackageReference Include="AltCode.Dixon" version="2020.3.11.19262-pre-release" />
    <!-- More packages go here as required -->
  </ItemGroup>
</Project>
```

You need this helper package
```
nuget BlackFox.VsWhere >= 1.0.0
```
in your `paket` directives, and FxCop under a VS2019 install like
```
let fxcop =
  if Environment.isWindows
  then 
    BlackFox.VsWhere.VsInstances.getAll()
    |> Seq.filter (fun i -> System.Version(i.InstallationVersion).Major = 16)
    |> Seq.map (fun i -> i.InstallationPath @@ "Team Tools/Static Analysis Tools/FxCop")
    |> Seq.filter Directory.Exists
    |> Seq.tryHead
  else None
```
Install Dixon (and any other tools) from the dummy project like (replacing `{dummy}` with whatever you called it
```
DotNet.restore (fun o ->
  { o with
      Packages = [ "./packages" ]
      Common = dotnetOptions o.Common }) "./Build/{dummy}.csproj"
```
and locate these items like
```
let toolPackages =
  let xml =
    "./Build/{dummy}.csproj"
    |> Path.getFullName
    |> XDocument.Load
  xml.Descendants(XName.Get("PackageReference"))
  |> Seq.map
       (fun x ->
       (x.Attribute(XName.Get("Include")).Value, x.Attribute(XName.Get("version")).Value))
  |> Map.ofSeq

let packageVersion (p: string) = p.ToLowerInvariant() + "/" + (toolPackages.Item p)
```
for example
```
let dixon =
  ("./packages/" + (packageVersion "AltCode.Dixon") + "/Rules")
  |> Path.getFullName
```
then the local merging can be done like
```
  fxcop 
  |> Option.iter (fun fx -> Directory.ensure "./packages/fxcop/"
                            let target = Path.getFullName "./packages/fxcop/"
                            let prefix = fx.Length

                            let check t pf (f : string) =
                              let destination = t @@ (f.Substring pf)
                              printfn "%A" destination
                              destination
                              |> File.Exists
                              |> not

                            Shell.copyDir target fx (check target prefix)

                            let rules = target @@ "Rules"
                            let pf2 = dixon.Length
                            Shell.copyDir rules dixon (check rules pf2)
    )
```

### When calling FxCop

Just locate the executable as
```
let fxcop =
  if Environment.isWindows then
    let expect = "./packages/fxcop/FxCopCmd.exe"
                 |> Path.getFullName 
    if File.Exists expect 
    then Some expect
    else None
  else
    None
``` 
and later code to the effect of 
```
if fxcop |> Option.isSome
then FxCop.run
       { FxCop.Params.Create() with
           ToolPath = Option.get fxcop
           ...
```


