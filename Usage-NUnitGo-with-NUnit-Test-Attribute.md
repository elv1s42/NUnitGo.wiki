The most simple way to add your test to HTML report is to add *NunitGoAction* Attribute for your Test method:

```csharp
[TestFixture]
public class TestClass1
{
    [Test, NunitGoAction]
    public void SimpleTest()
    {
        Assert.AreEqual(1, 1);
    }
}
```

You can also specify TestProject name, TestClass name, Test name and set Guid string for your test. This names are used to generate hierachical test list. **Each test must have unique Guid string**.

```csharp
[TestFixture]
public class TestClass1
{
    [Test, NunitGoAction(
            "11111111-1111-1111-1111-111111111111", 
            "Project name", 
            "Class name", 
            "Test name")]
    public void SimpleTest()
    {
        Assert.AreEqual(1, 1);
    }
}
```
 