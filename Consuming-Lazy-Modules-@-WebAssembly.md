BlazorLazyLoading needs to be installed in the Blazor host (server and wasm).

# WebAssembly Host
The following nuget package includes everything you need to support lazy loading on **Blazor WebAssembly** (when statically published or using DevServer).<br/>

It can be installed by adding the following line inside the csproj:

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

> We will talk about `ModuleHints` in [**Configuring Lazy Loading**](https://github.com/isc30/blazor-lazy-loading/wiki/Configuring-Lazy-Loading), feel free to navigate there 😃 