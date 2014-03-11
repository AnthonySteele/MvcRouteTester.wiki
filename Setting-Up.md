Here's a set up to get you started for routes defined by code. `RouteConfig` is the standard class that sets up eh routing table:

```c#
[TestFixture]
public class HasRouteTests
{
	private RouteCollection routes;
	
	[SetUp]
	public void MakeRouteTable()
	{
		routes = new RouteCollection();
		RouteConfig.RegisterRoutes(routes);
	}

	[Test]
	public void HasRoutesInTable()
	{
		Assert.That(routes.Count, Is.GreaterThan(0));
	}

	[Test]
	public void HasEmptyRoute()
	{
		RouteAssert.HasRoute(routes, "/");
	}
````

Here's a set up for attribute routes:

```c#
[TestFixture]
public class RouteTests
{
	private RouteCollection routes;
	
	[SetUp]
	public void Setup()
	{
		routes = new RouteCollection();
		routes.MapAttributeRoutesInAssembly(typeof(HomeController));
	}

```

The support for testing attribute routes is enabled by a fragile hack - reflecting into the MVC code to call an internal. If you care about testing attribute routes and want to have a supported way to do this, [see and vote on the issue here](https://aspnetwebstack.codeplex.com/workitem/1445).