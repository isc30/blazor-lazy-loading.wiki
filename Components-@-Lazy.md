# &lt;Lazy /&gt;

Renders a Component (`IComponent`) from a Lazy Module based on it's **Name** or **TypeFullName** (*string*).

This Component needs to exist in a *known* Lazy Module, either [hinted directly](Configuring-Lazy-Loading-@-Server#modulehints) or using [ModulesHost strategy](Creating-a-Lazy-Loadable-Module#creating-an-aggregated-module).

# Render by using TypeFullName

The is no extra prerequisite to render an `IComponent` by using **TypeFullName**:

```xml
<Lazy Name="MyApplication.Hello" />
```

This snippet renders a `Hello` Component assuming the type is `MyApplication.Hello`. It will **automatically fetch** the manifests, consume them to **locate** the Component and **download** the minimum assemblies to make it work 😄

# Named Components

It is possible to **manually name** your Components and use that name later to resolve them.<br />
This is done by adding a simple **attribute** `BlazorLazyLoading.LazyNameAttribute` to your Component:

* Syntax: `.razor`
    ```razor
    @attribute [LazyName("SayHello")]
    <h1>Hello!</h3>
    ```

* Syntax: `.cs`
    ```cs
    [LazyName("SayHello")]
    public class Hello : IComponent { ... }
    ```

And then **render** it like the following:

```xml
<Lazy Name="SayHello" />
```

In order to *debug* if your component **name** is generated properly, you can check the contents of `_lazy.json`.
```json
{
    "MyApplication": {
        "Components": [
            {
                "TypeFullName": "MyApplication.Hello",
                "Name": "SayHello"
            }
        ]
    }
}
```
