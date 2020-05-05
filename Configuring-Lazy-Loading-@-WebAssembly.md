The following nuget package includes everything you need to support lazy loading on **Blazor WebAssembly** (when statically published, using DevServer or using [DualMode](https://github.com/Suchiman/BlazorDualMode)).<br/>

It can be installed by adding the following line inside the host csproj:

```xml
<PackageReference Include="BlazorLazyLoading.Wasm" Version="1.0.0" PrivateAssets="all" />
```

It will also require to be initialized from **Program.cs** by adding the following lines:<br/>

```cs
builder.Services.AddLazyLoading(new LazyLoadingOptions
{
    ModuleHints = new[] { "ModulesHost" }
});
```

# Configuring the Linker

In order to load assemblies dynamically, the linker can be a big issue since it is **enabled** for release builds **by default**.

There are 2 ways of approaching this:

### Disabling the Linker (easy)

This option sounds worse that it is in reality. Yes, disabling the linker will ship mscorlib and netstandard as initial download to the browser, *BUT* that's all. The initial impact won't be big if we Lazy Load the rest of the application.

```xml
<BlazorWebAssemblyEnableLinking>false</BlazorWebAssemblyEnableLinking>
```

### Using LinkerConfig.xml

Even if this solution is more advanced, it will give us the best performance.

https://docs.microsoft.com/en-us/aspnet/core/host-and-deploy/blazor/configure-linker?view=aspnetcore-3.1#control-linking-with-a-configuration-file

# LazyLoadingOptions

* #### ModuleHints

  In order to find the `_lazy.json` manifest files and DLLs, you need to specify *at least* an entry-point to a lazy module. This **must** be done by passing the *"known modules"* as **string**.

  >Specifies a list of Module Names (hints) to:
  >- Download DLLs from them
  >- Use their manifest to locate lazy resources

# Advanced Scenario