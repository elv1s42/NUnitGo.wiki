Test events are used to save some action's duration during the test run and then display in test run HTML report.

Here is an example of using test events:

```csharp
        [Test, NunitGoAction("11111111-1111-1111-1111-111111111111", 
                "Project1", "Subsystem1", "Successful test with 3 events")]
        public void SuccessTestThreeEvents()
        {
            //first test event started:
            NunitGo.EventStarted("Checking some stuff 1");
            
            //some action here
            
            //event finished:
            NunitGo.EventFinished("Checking some stuff 1");
            //second test event:
            NunitGo.EventStarted("Checking some stuff 2");
            //third test event
            NunitGo.EventStarted("Checking some stuff 3");
            //some things are checked here...
            NunitGo.EventFinished("Checking some stuff 3");
            NunitGo.EventFinished("Checking some stuff 2");
            
        }
```

This code gives the following output inside HTML test page:


<p align="center">
  <img src="https://github.com/elv1s42/NUnitGo/blob/master/ReportScreenshots/testHistory.png?raw=true" alt="Test history example">
</p>