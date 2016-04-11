Each test may have several Remarks, which will be displayed on Test History. `TestRemark` attribute contains information about some changes in the code or bugs and the date of this changes.

Here is a simple example:

```csharp
       [Test, NunitGoAction("11111111-1111-1111-1111-111111111100", 
             "Project1", "Subsystem1", "Test name")]
        [TestRemark("Test was changed", 2016, 4, 7, 14, 23)] //Changes added at 14:23, 4/7/2016 ( 4 April, 2016)
        public void TestWithRemark()
        {
            //...
            Assert.AreEqual(2, 2);
        }
```
