There are a number of ways to handle unresolved (or missing) tenants. If you're doing sub-domain based resolution this might happen when someone navigates to http://tenant-not-here.yourdomain.com.

### Providing a Default Instance

This is perhaps the easiest option, just have your resolver return a default instance if no matching tenant is found:

    public class AppTenantResolverWithDefaultInstance : UriTenantResolver<AppTenant>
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

### Redirecting to another site/application

Alternatively you may wish to redirect the visitor somewhere else if a Tenant could not be resolved, such as a specific landing page on your marketing site.

To do this you need to ensure your `ITenantResolver` instance returns null if no tenant can be resolved:

    public class AppTenantResolver : UriTenantResolver<AppTenant>
    {
        private Dictionary<string, string> mappings = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase)
        {
            { "localhost", "Tenant 1"},
            { "dev.local2", "Tenant 2"}
        };
        
        public override Task<TenantContext<AppTenant>> ResolveAsync(Uri uri)
        {
            string tenantName = null;
            TenantContext<AppTenant> tenantContext = null;

            if (mappings.TryGetValue(uri.Host, out tenantName))
            {
                tenantContext = new TenantContext<AppTenant>(new AppTenant { Name = tenantName });
            }

            return Task.FromResult(tenantContext);
        }
    }

Notice that if no hostname is matched, we return a `null` instance of `TenantContext<AppTenant>`.

Of course if we leave it at that and your application depends on a "current" Tenant then it will blow up. To add the redirect we have an additional piece of middleware you can hook into the request pipeline. Update your `startup.cs` file as below:

    public class Startup
    {
        public void Configuration(IAppBuilder app)
        {
            app.UseMultitenancy(new AppTenantResolver())
                .RedirectIfTenantNotFound<AppTenant>("https://github.com/saaskit/saaskit/wiki", permanentRedirect: false);
        }
    }

With that in place, any unresolved requests will result in a redirect to the specified URL.