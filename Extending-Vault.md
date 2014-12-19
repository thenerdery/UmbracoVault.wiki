Vault is built for extensibility. It's built such that additional `TypeHandler`s can be easily added, and additional libraries can be included alongside it.

For a great, simple example of this, check out the [UmbracoVault.uComponents](https://github.com/kensykora/UmbracoVault.uComponents) project.

## Vault's Mapping Process

This diagram overviews what happens when Vault decides that an umbraco property field needs to be mapped to an object property.

![Property Mapping](img/property-mapping.png)

## Extending Vault

When you wish to map to a data type that isn't an Umbraco object but has a specific class, these primary tasks needed to be performed:

 1. Create a class that implements `UmbracoVault.TypeHandlers.ITypeHandler`
 1. Register the TypeHandler with the `UmbracoVault.TypeHandlers.TypeHandlerFactory`.
 1. (Optional) Extend `UmbracoPropertyAttribute` to declare a specific type handler to an existing type
 
 
### UmbracoVault.TypeHandlers.ITypeHandler

Type Handlers have 1 job: Take an Umbraco property value, and map it to a specified object type. Each type handler does this, by implementing this interface:

```
    public interface ITypeHandler
    {
        object GetAsType<T>(object input);
        System.Type TypeSupported { get; }
    }
``` 

A simple Type Handler that maps a property to a string will look like this:

```
    public class StringTypeHandler : ITypeHandler
    {
        public object GetAsType<T>(object input)
        {
			return Get(input.ToString());
    	}

        public Type TypeSupported
        {
            get { return typeof (string); }
        }
    }
```

Lastly, register the type handler with the `UmbracoVault.TypeHandlers.TypeHandlerFactory`. This can be done in two ways.

 1. Explicitly register the type on your application init methods.
 1. Add the assembly attribute `UmbracoVault.Attributes.ContainsVaultTypeHandlers` to your C# project for auto-registration.


#### Manual Registration
```
    //Global.asax.cs or equivalent
    public class Global : UmbracoApplication
    {
        protected override void OnApplicationStarting(object sender, System.EventArgs e)
        {
            DefaultRenderMvcControllerResolver
                .Current
                .SetDefaultControllerType(typeof(VaultDefaultGenericController)); //optional

            Vault.RegisterViewModelNamespace("ReferenceWebsite.Models", "ReferenceWebsite");
            UmbracoVault.TypeHandlers.TypeHandlerFactory..RegisterTypeHandler<CustomTypeHandler>();
        }
    }

```

#### Auto Registration

Vault, on initialization, will automatically search for type handlers to register such that manual registration is not needed. To do this, simply qualify your assembly by putting the assembly attribute somewhere in your class files (`Properties/AssemblyInfo.cs` is a great place for this)

```
    //Properties/AssemblyInfo.cs

    [assembly: AssemblyTitle("UmbracoVault.Tests")]
    [assembly: AssemblyDescription("")]
    [assembly: AssemblyConfiguration("")]
    ...
    [assembly: ContainsUmbracoVaultTypeHandlers]
    ...
```

All types within your assembly that implement `UmbracoVault.TypeHandlers.ITypeHandler` will be auto loaded. It is possible to exclude specific type handlers from being auto loaded by decorating with the property `UmbracoVault.Attributes.IgnoreTypeHandlerAutoRegistration`. In order to properly use these type handlers, you will need to extend `UmbracoProperty` and explicitly set the `TypeHandler` with an instance of your type handler within the attribute. See below for more on this.

```
	//Will not be auto loaded by Vault.
    [IgnoreTypeHandlerAutoRegistration]
    public class AutoRegisteredTypeHandler : ITypeHandler
    {
        public object GetAsType<T>(object input)
        {
            throw new NotImplementedException();
        }

        public Type TypeSupported { get { return typeof (AutoRegisteredType); } }
    }

    public class AutoRegisteredType { }
```

### UmbracoVault.Attributes.UmbracoPropertyAttribute

In order for your objects to declare that they need to use this specific property