The following nuget package includes everything you need to support lazy loading on **Blazor Server** and **Prerendering**.<br/>

It can be installed by adding the following line inside the csproj:

```xml
<PackageReference Include="BlazorLazyLoading.Server" Version="1.0.0" PrivateAssets="all" />
```

It will also require to be initialized from **Startup.cs** by adding the following lines:<br/>

```cs
public class Startup
{
    public void ConfigureServices(IServiceCollection services)
    {
        services.AddLazyLoading(new LazyLoadingOptions
        {
            ModuleHints = new[] { "ModulesHost" }
        });
    }

    public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
    {
        // ideally after calling app.UseStaticFiles()
        app.UseLazyLoading(); // serves DLL and PDB files as octet/stream
    }
}
```

> We will talk about `ModuleHints` in [**Configuring Lazy Loading**](https://github.com/isc30/blazor-lazy-loading/wiki/Configuring-Lazy-Loading), feel free to navigate there 😃 