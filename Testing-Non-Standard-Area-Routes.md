If you use non-standard routes in areas, you use a function like _RegisterAreaRoutes_ function below. It creates
an instance of the area registration, a context and passes that into the areas registration function.

	public class MyRouteTests
	{
		public MyRouteTests()
		{
			var routes = new RouteCollection();

			RegisterAreaRoutes<MyAreaRegistration>(routes);
		}

		public void RegisterAreaRoutes<TAreaRegistration>(RouteCollection routes) where TAreaRegistration : AreaRegistration, new()
		{
		    var area = new TAreaRegistration();
		    var ctx = new AreaRegistrationContext(area.AreaName, routes);
		    area.RegisterArea(ctx);
		}
	}