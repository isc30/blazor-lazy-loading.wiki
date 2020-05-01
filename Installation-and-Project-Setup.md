In this section we will explore 2 things:
* Installation of BlazorLazyLoading via NuGet
* Project setup to enable lazy loading

# Installation
There are 4 packages available, each of them with a very specific responsability.

## - BlazorLazyLoading.Server
This package includes everything you need to support lazy loading on **Blazor Server** or **prerendering**.<br/>
It can get installed by adding the following line inside the csproj:

```xml
<PackageReference Include="BlazorLazyLoading.Server" Version="1.0.0" PrivateAssets="all" />
```

It will also require to be initialized from **Startup.cs** by adding the following lines:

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
        // Ideally after app.UseStaticFiles()
        app.UseLazyLoading();
    }
}
```