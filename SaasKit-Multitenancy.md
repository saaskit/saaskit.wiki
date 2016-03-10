SaasKit Multitenancy provides various components and middleware that can be used to provide multi-tenant capabilities to your ASP.NET applications.

It has been designed to work alongside existing ASP.NET frameworks and is extremely lightweight. Almost all functionality is "opt-in".

### Installation

You can install the  SaasKit Multitenancy packages from [Nuget](https://www.nuget.org/packages?q=SaasKit). Note that this is **pre-release code**. Use in production at your own risk!

The framework specific packages pull in the OWIN hosting adaptors necessary for the SaasKit Multitenancy components to work.

#### ASP.NET MVC

`PM> Install-Package SaasKit.Multitenancy.Mvc -Version 0.0.2-pre`

#### ASP.NET Web API

`PM> Install-Package SaasKit.Multitenancy.WebApi -Version 0.0.2-pre`

#### Core

`PM> Install-Package SaasKit.Multitenancy -Version 0.0.2-pre`

*Suitable for any other OWIN compatible framework*

### Contributing

See the [dev](https://github.com/saaskit/saaskit/tree/dev) branch for the latest code.