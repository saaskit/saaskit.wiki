> > ****Please note, this information is out of date for the current release of SaasKit.Multitenancy, and contains instructions relevant to the older versions that supported ASP.NET MVC 5 and Web API 2. For the current version, which only supports ASP.NET Core, please refer to the [source samples](https://github.com/saaskit/saaskit/tree/master/samples) and to [the blog](http://benfoster.io/blog/tagged/saaskit).****

The core functionality provided by SaasKit Multitenancy is Tenant Resolution. The tenant resolution middleware identifies the current tenant using a *tenant resolver* and adds it to the OWIN environment so that it is available to other middleware or application frameworks.

The `ITenantResolver` interface has the following definition:

    public interface ITenantResolver<TTenant>
    {
        Task<TenantContext<TTenant>> ResolveAsync(IDictionary<string, object> environment);
    }

We make no assumptions about what your tenant is, or how it should be resolved. Instead it is down to you to decide how to *identity* your tenants based on the current request (the OWIN `environment`). Whilst you're free to implement `ITenantResolver` we also provide some base resolvers to handle URI and User based resolution.

The examples below use a simple POCO for tenants - you can use whatever you like:

    public class AppTenant
    {
        public string Name { get; set; }
    }

### URI Resolution

To resolve tenants based on the URI use `UriTenantResolver`. For example, to perform Hostname based resolution: 

    public class AppTenantResolver : UriTenantResolver<AppTenant>
    {
        public override Task<TenantContext<AppTenant>> ResolveAsync(Uri uri)
        {
            AppTenant tenant = null;
            if (uri.Host.Equals("dev.local", StringComparison.OrdinalIgnoreCase))
            {
                tenant = new AppTenant { Name = "Tenant 2" };
            }
            else // Default Tenant
            {
                tenant = new AppTenant { Name = "Tenant 1" };
            }

            return Task.FromResult(new TenantContext<AppTenant>(tenant));
        }
    }

### User (Principal) Resolution

To resolve the tenant based on the current user (principal) use `CurrentUserTenantResolver`. For example, to perform Claim based resolution (assuming you're using the ASP.NET Identity middleware):

    public class AppTenantResolver : CurrentUserTenantResolver<AppTenant>
    {
        public override Task<TenantContext<AppTenant>> ResolveAsync(IPrincipal user)
        {
            var claimsPrincipal = user as ClaimsPrincipal;
            var tenantName = claimsPrincipal.FindFirst("tenantName").Value;
            return Task.FromResult(new TenantContext<AppTenant>(new AppTenant { Name = tenantName }));
        }
    }

Tenant Resolvers should return a `TenantContext<TTenant>` instance or `null` if a tenant could not be resolved. The tenant context allows us to add additional capabilities (e.g. tenant-scoped dependencies) without constraining the `TTenant` type you use.

### Adding the Tenant Resolution Middleware

Use `app.UseMultitenancy` to add the SaasKit Multitenancy middleware:

    public class Startup
    {
        public void Configuration(IAppBuilder app)
        {
            app.UseMultitenancy(new AppTenantResolver());
        }
    }

### Get the Current Tenant

#### OWIN Environment

```
// Get the tenant context
TenantContext<AppTenant> tenantContext = environment.GetTenantContext<AppTenant>();

// Get the tenant instance
AppTenant tenant = environment.GetTenant<AppTenant>();
```

#### ASP.NET MVC

Get the tenant context/instance from the current Http Context (`HttpContextBase`) or Request (`HttpRequestBase`):

```
// Get the tenant context
TenantContext<AppTenant> tenantContext = httpContext.GetTenantContext<AppTenant>();

// Get the tenant instance
AppTenant tenant = httpContext.GetTenant<AppTenant>();
```

#### ASP.NET Web API

Get the tenant context/instance from the current Http Request (`HttpRequestMessage`):

```
// Get the tenant context
TenantContext<AppTenant> tenantContext = request.GetTenantContext<AppTenant>();

// Get the tenant instance
AppTenant tenant = request.GetTenant<AppTenant>();
```
