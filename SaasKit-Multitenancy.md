SaasKit Multitenancy provides a number of components and middleware that can be used to provide multi-tenant capabilities to an ASP.NET application.

### Getting Started

You can install the  SaasKit Multitenancy packages from [Nuget](https://www.nuget.org/packages?q=SaasKit). Note that this is **pre-release code**. Use in production at your own risk!

The framework specific packages pull in the OWIN hosting adaptors necessary for the SaasKit Multitenancy components to work.

For ASP.NET MVC:

`PM> Install-Package SaasKit.Multitenancy.Mvc -Pre`

For ASP.NET Web API

`PM> Install-Package SaasKit.Multitenancy.WebApi -Pre`

For the Core package (suitable for any other OWIN compatible framework)

`PM> Install-Package SaasKit.Multitenancy -Pre`

