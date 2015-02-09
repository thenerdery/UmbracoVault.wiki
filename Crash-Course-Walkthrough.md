## Crash Course Walkthrough

Ready.. Set... GO! Read through, and we'll show you the basics in a ~30 min walkthrough.

### 1. Open Up Visual Studio - Create new Project

Create a new Web Application in Visual Studio. Select the "Empty" template with no other references or folders. Unit tests not needed.

### 2. Install Umbraco

Go through the typical process of getting Umbraco 6 running via NuGet.

```PowerShell
PM> Install-Package UmbracoCms -Version 6.2.1
```

### 3. Change default template to Razor

Open `/config/umbracoSettings.config` and change the `defaultRenderingEngine` to Mvc:

```xml
...
<templates>
  ...
  <defaultRenderingEngine>Mvc</defaultRenderingEngine>
</templates>
...

```

### 3. Create a Document Type

Create a new document type and matching template.

![Create Document Type](img/walkthrough-2.png)

Add these properties:

 * Headline (textstring)
 * Headline Image (Media Picker)
 * Body Content (Rich Text)

### 4. Create a homepage document with this type.

![Create Document ](img/walkthrough-create-document.png)

Publish the document.
 
### 5. Install Vault

```PowerShell
PM> Nuget.exe Sources Add -Name NerderyNuget -Source https://nuget.nerderylabs.com/nuget
PM> Install-Package UmbracoVault -Source NerderyNuget
```

### 6. Create View Model
 
In Visual Studio, create a new view model class called `BasicContentViewModel.cs` in your site.

```cs
using System;
using System.Collections.Generic;
using System.Linq;

using UmbracoVault.Attributes;

namespace WebApplication1
{
    [UmbracoEntity(AutoMap = true)]
    public class BasicContentViewModel
    {
        public string Headline { get; set; }
        public string BodyContent { get; set; }
        public UmbracoImage HeadlineImage { get; set; }
    }

    [UmbracoMediaEntity(AutoMap = true)]
    public class UmbracoImage
    {
        [UmbracoProperty(Alias = "umbracoFile")]
        public string Url { get; set; }
        public string Alt { get; set; }
    }
}
```

### 7. Register Vault Controllers

 In your `Global.asax.cs` file, Register the view model namespace like so:

```cs
using System;
using System.Collections.Generic;
using System.Linq;

using Umbraco.Web;
using Umbraco.Web.Mvc;

using UmbracoVault;
using UmbracoVault.Controllers;

namespace WebApplication1
{
    public partial class Global : UmbracoApplication
    {
        protected override void OnApplicationStarting(object sender, EventArgs e)
        {
            base.OnApplicationStarting(sender, e);
            DefaultRenderMvcControllerResolver
                .Current
                .SetDefaultControllerType(
                    typeof(VaultDefaultGenericController));

            Vault.RegisterViewModelNamespace("WebApplication1", "WebApplication1");
        }
    }
}
```

### 8. Create the View

If you created a template with the document type above, you'll already have a .cshtml file in the Views directory. Include this in your VS project and have it look like this:

<pre>
@model WebApplication1.BasicContentViewModel
@{
    Layout = null;
}
&lt;h1&gt;@Model.Headline&lt;/h1&gt;
@if (Model.HeadlineImage != null)
{
    &lt;img src="@Model.HeadlineImage.Url" alt="@Model.HeadlineImage.Alt"/&gt;
}
@Html.Raw(Model.BodyContent)

</pre>

### 9. View the page

That's it! Your page should now be published and visible with your view model.

![Finished Template](img/walkthrough-final.png)