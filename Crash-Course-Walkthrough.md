## Crash Course Walkthrough

Ready.. Set... GO! Read through, and we'll show you the basics in a ~30 min walkthrough.

### 1. Open Up Visual Studio - Create new Project

Create a new Web Application in Visual Studio. Select the "Empty" template with no other references or folders. Unit tests not needed.

### 2. Install Umbraco

Go through the typical process of getting Umbraco 6 running via NuGet.

```
PM> install-package UmbracoCms -Version 6.2.1
```

### 3. Change default template to Razor

Open `/config/umbracoSettings.config` and change the `defaultRenderingEngine` to Mvc:

```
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
 
### 4. Install Vault

```
PM> Nuget.exe Sources Add -Name NerderyNuget -Source http://nuget.nerderylabs.com/nuget
PM> Install-Package UmbracoVault -IncludePrerelease -Source NerderyNuget
```

 
### 4. Create View Model
 
 In Visual Studio, create a new view model class called `BasicContent.cs`