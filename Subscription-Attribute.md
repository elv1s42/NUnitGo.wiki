`Subscription` attribute is used to receive Emails about test results. This attribute allows multiple usage (one test can be connected with several suscriptions).
There are three ways to use this attribute.

First way is to specify `Subscription` with any number of email strings. Example:

```csharp
[TestFixture]
public class TestClass1
{
    [Test, NunitGoAction]
    [Subsciption("tester1@test.test", "tester2@test.test")]
    public void SimpleTest()
    {
        Assert.AreEqual(1, 1);
    }
}
```
Second way is to specify `Subscription` name, then NUnitGo will send Emails with result for all tests with this attribute. Email addresses are taken from Config file. Example:

```csharp
[TestFixture]
public class TestClass1
{
    [Test, NunitGoAction]
    [Subsciption(Name = "TestSubscription1")]
    public void SimpleTest()
    {
        Assert.AreEqual(1, 1);
    }
}
```

Third way is to specify `Subscription` details inside XML file, then NUnitGo will send Emails with test result for all tests with this attribute. Email addresses are taken from subscription XML file. Example:

```csharp
[TestFixture]
public class TestClass1
{
    [Test, NunitGoAction]
    [Subsciption(FullPath = "SubscriptionMulti.xml")]
    public void SimpleTest()
    {
        Assert.AreEqual(1, 1);
    }
}
```

Where SubscriptionMulti.xml:

```xml
<?xml version="1.0"?>
<Subsciption xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <Name>TestSubscriptionMulti</Name>
  <TargetEmails>
    <Address>
      <Email>tester1@test.test</Email>
    </Address>
  </TargetEmails>
</Subsciption>
```