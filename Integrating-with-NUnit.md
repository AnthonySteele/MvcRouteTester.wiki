MVCRouteTester can easily be integrated with NUnit. 

MVCRouteTester  is now agnostic of unit testing libraries and will fail a test by throwing an exception. This allows it to be used with any unit testing framework and not depend on any of them. But you can inject the dependency on NUnit.

Integration replaces the exception thrown with a regular NUnit assert failure instead. This will provide better error messages and more uniformity.

First make an assert engine - a class that implements `IAssertEngine`. The class looks like this:

```c#
using MvcRouteTester.Assertions;
using NUnit.Framework;

public class NunitAssertEngine : IAssertEngine
{
	[System.Diagnostics.DebuggerNonUserCode]     
	public void Fail(string message)
	{
		Assert.Fail(message);
	}

	[System.Diagnostics.DebuggerNonUserCode]
	public void StringsEqualIgnoringCase(string s1, string s2, string message)
	{
		if (string.IsNullOrEmpty(s1) && string.IsNullOrEmpty(s2))
		{
			return;
		}

		StringAssert.AreEqualIgnoringCase(s1, s2, message);
	}
}
```
The method `StringsEqualIgnoringCase` is not just a wrapper over `Fail` as then we would lose out on the string comparison details that `StringAssert.AreEqual` provides. 

Then make sure to use the assert engine in your tests like this:

```c#
[TestFixture]
public class RoutesTests
{
	[SetUp]
	public void SetupRouteTests()
	{
		RouteAssert.UseAssertEngine(new NunitAssertEngine());
	}
	
	....
```
