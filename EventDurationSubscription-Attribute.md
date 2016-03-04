`EventDurationSubscription` attribute is used to receive Emails about duration of some [test events](https://github.com/elv1s42/NUnitGo/wiki/Test-Events). This attribute allows multiple usage (one test can be connected with several suscriptions).

There are three ways to use this attribute.
First way is to specify `EventDurationSubscription` with any number of email strings. Example:


```csharp
        //This is the name of test event:
        private const string EventName = "Checking some stuff 1";

        //This is the maximum alowded difference between event duration 
        //for current test run and previous test run. If the difference between 
        //event duration for current test run and previous test run 
        //is more then MaxDifference, then Email will be sent 
        private const double MaxDifference = 0.01;

        [Test, NunitGoAction("11111111-1111-1111-1111-111111111111", 
                "Project1", "Subsystem1", "Successful test with 3 events")]
        [EventDurationSubscription(EventName, MaxDifference, 
                "tester1@test.test", "tester2@test.test")]
        public void SomeTest()
        {
            //first test event started:
            NunitGo.EventStarted(EventName);
            
            //some action here
            
            //event finished:
            NunitGo.EventFinished(EventName);
            
        }
```

Second way is to specify `EventDurationSubscription` name, then NUnitGo will send Emails with result for all tests with this attribute. Email addresses are taken from NUnitGoConfig file. Example:

Third way is to specify `EventDurationSubscription` details inside XML file, then NUnitGo will send Emails with test result for all tests with this attribute. Email addresses are taken from subscription XML file.