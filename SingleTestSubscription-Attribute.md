`SingleTestSubscription` attribute is used to receive Emails about test result. This attribute doesn't allow multiple usage.
There are three ways to use this attribute.

First way is to add `SingleTestSubscription` attribute with any number of email strings. Example:

```csharp
[TestFixture]
public class TestClass1
{
    [Test, NunitGoAction]
    [SingleTestSubsciption("tester1@test.test", "tester2@test.test")]
    public void SimpleTest()
    {
        Assert.AreEqual(1, 1);
    }
}
```

Second way is to add `SingleTestSubscription` attribute, then NUnitGo will find target emails inside Config file (by test Guid)

```csharp
[TestFixture]
public class TestClass1
{
    [Test, NunitGoAction]
    [SingleTestSubsciption]
    public void SimpleTest()
    {
        Assert.AreEqual(1, 1);
    }
}
```

Third way is to specify subscription details inside XML file, then Email addresses are taken from subscription XML file. Example:

```csharp
[TestFixture]
public class TestClass1
{
    [Test, NunitGoAction("11111111-1111-1111-1111-111111111111")]
    [SingleTestSubsciption(FullPath = "SubscriptionSingle.xml")]
    public void SimpleTest()
    {
        Assert.AreEqual(1, 1);
    }
}
```

Where SubscriptionSingle.xml:

```xml
<?xml version="1.0"?>
<SingleTestSubscription xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <TestGuid>11111111-1111-1111-1111-111111111111</TestGuid>
  <TargetEmails>
    <Address>
      <Email>tester2@test.test</Email>
    </Address>
  </TargetEmails>
</SingleTestSubscription>
```