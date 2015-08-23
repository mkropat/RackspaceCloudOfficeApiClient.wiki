```csharp
var client = new Rackspace.CloudOffice.ApiClient();

var adminDetails = await Task.WhenAll(
	from a in await client.GetAll("/v1/customers/me/admins", "admins")
	where a.type == "limited" // example restriction
	select (Task<dynamic>) client.Get("/v1/customers/me/admins/" + a.adminId));
```