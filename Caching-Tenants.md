If resolving or initialising your tenants is an expensive operation you may want to cache the generated `TenantContext` instances.

Another reason for doing this is if you have tenant-scoped dependencies. `TenantContext` has a `Properties` object dictionary that can be used to store objects that you need to access at runtime. By using the `CachedTenantResolver` you can ensure that the same `TenantContext` instance is used for every request made to a specific tenant.

Note: Internally the `CachedTenantResolver` uses `System.Runtime.Caching.MemoryCache`.

### Caching Tenant Instances

The `CachedTenantResolver` is a *decorating* resolver that wraps your [[tenant resolver implementation|https://github.com/saaskit/saaskit/wiki/Getting-Started]]. In addition to your resolver instance, you need to provide:

1. A function that returns the identifier(s) that should be used as keys to cache the tenant context and match against the request.
2. A function that returns the information in the request that should be used as the cache lookup value.

Suppose we have the following class to represent our tenant:

    public class AppTenant
    {
        public string Name { get; set; }
        public IEnumerable<string> Hostnames { get;set; }
    }

And the following tenant resolver implementation:

    public class AppTenantResolver : UriTenantResolver<AppTenant>
    {
        private Dictionary<string, string> mappings = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase)
        {
            { "localhost", "Tenant 1"},
            { "dev.local", "Tenant 2"}
        };
        
        public override Task<TenantContext<AppTenant>> ResolveAsync(Uri uri)
        {
            string tenantName = null;
            TenantContext<AppTenant> tenantContext = null;

            if (mappings.TryGetValue(uri.Host, out tenantName))
            {
                tenantContext = new TenantContext<AppTenant>(new AppTenant { Name = tenantName, Hostnames = new[] { uri.Host } });
                tenantContext.Properties.Add("Created", DateTime.UtcNow);
            }

            return Task.FromResult(tenantContext);
        }
    }

Notice that we're setting the `Hostnames` property of the tenant and also storing a timestamp of the tenant context creation date (so we can check the cache is working correctly).

Now we just need to set up our cached resolver:

	var cachedResolver = new CachedTenantResolver<AppTenant>(
	    new AppTenantResolver(),
	    t => t.Hostnames,
	    RequestIdentification.FromHostname()
	);

	app.UseMultitenancy(cachedResolver);

Here we're using the lambda function `t => t.Hostnames` to indicate that the `Hostnames` of the `AppTenant` contain the keys that should be used for the cache. If you only had one hostname or URL you might just use something like `t => new[] { t.MySingleHostname }`.

We also need to provide a `RequestIdentificationStrategy` which has the following signature:

`public delegate string RequestIdentificationStrategy(IDictionary<string, object> environment);`

For hostname matching I'm using the built-in strategy `RequestIdentification.FromHostname()` which simply returns the hostname of the current request.

The [[sample application|https://github.com/saaskit/saaskit/blob/master/samples/SaasKit.Multitenancy.Samples.Mvc/Views/Home/Index.cshtml]] has been updated to use a cached resolver and output the instance creation date to validate the cache is working as expected.