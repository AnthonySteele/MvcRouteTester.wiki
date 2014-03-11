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
		routes.MapAttributeRoutesInAssembly(typeof(HomeAttrController));
	}

	[Test]
	public void HasRoutesInTable()
	{
		Assert.That(routes.Count, Is.GreaterThan(0));
	}

```