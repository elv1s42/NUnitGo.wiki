Here is the example of XML config file: 

```xml
<?xml version="1.0"?>
<NunitGoConfiguration xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <LocalOutputPath>C:\_NUnitGoResults</LocalOutputPath>
  <TakeScreenshotAfterTestFailed>true</TakeScreenshotAfterTestFailed>
  <GenerateReport>true</GenerateReport>
  <SendEmails>true</SendEmails>
  <AddLinksInsideEmail>true</AddLinksInsideEmail>
  <ServerLink>http://ServerAddress/Reports/ReportFolder/</ServerLink>
  <Subsciptions>
    <Subsciption>
      <Name>TestSubscription1</Name>
      <TargetEmails>
        <Address>
          <Email>tester1@test.test</Email>
        </Address>
      </TargetEmails>
    </Subsciption>
    <Subsciption>
      <Name>TestSubscription2</Name>
      <TargetEmails>
        <Address>
          <Email>tester2@test.test</Email>
        </Address>
      </TargetEmails>
    </Subsciption>
  </Subsciptions>
  <SingleTestSubscriptions>
    <SingleTestSubscription>
      <TestGuid>11111111-1111-1111-1111-111111111111</TestGuid>
      <TargetEmails>
        <Address>
          <Email>tester1@test.test</Email>
        </Address>
      </TargetEmails>
    </SingleTestSubscription>
    <SingleTestSubscription>
      <TestGuid>11111111-1111-1111-1111-1111111111123</TestGuid>
      <TargetEmails>
        <Address>
          <Email>tester1@test.test</Email>
        </Address>
      </TargetEmails>
    </SingleTestSubscription>
  </SingleTestSubscriptions>
  <EventDurationSubscriptions>
    <EventDurationSubscription>
      <Name>EventDurationSubscription1</Name>
      <TargetEmails>
        <Address>
          <Email>tester2@test.test</Email>
        </Address>
      </TargetEmails>
    </EventDurationSubscription>
  </EventDurationSubscriptions>
  <SmtpHost>smtp.gmail.com</SmtpHost>
  <SmtpPort>587</SmtpPort>
  <EnableSsl>false</EnableSsl>
  <SendFromList>
    <Address>
      <Email>Autotests@test.test</Email>
      <Name>Autotests</Name>
    </Address>
  </SendFromList>
  <TestHistoryDaysLength>5</TestHistoryDaysLength>
  <MaxTestVersionsNumber>10</MaxTestVersionsNumber>
</NunitGoConfiguration>
```

**LocalOutputPath** - path for saving report;   
**TakeScreenshotAfterTestFailed** - if `true`, NUnitGo will take screenshots for unsuccessful tests;   
**GenerateReport** - if `true`, NUnitGo will generate HTML report;   
**SendEmails** - if `true`, NUnitGo will send emails for all subscriptions;   
**AddLinksInsideEmail** - if `true`, NUnitGo will add links for all tests inside Emails;   
**ServerLink** - link to server address of HTML report;    
**Subscriptions** - list of *Subscription*:   
* **Name** - this name is used inside `Subscription` attribute;   
* **TargetEmails** - list of Emails of subscription;   
      
**SingleTestSubscriptions** - list of *SingleTestSubscription*:   
* **TestGuid** - Guid of the test;
* **TargetEmails** - list of Emails of subscription;   
  
**TestHistoryDaysLength** - if some test information is older than `TestHistoryDaysLength` days, it will be deleted;   
**MaxTestVersionsNumber** - if test versions number is more than 'MaxTestVersionsNumber', all old versions will be deleted;   

**SmtpHost** - email server address;   
**SmtpPort** - email port number;   
**EnableSsl** - enable/disable ssl;    
**SendFromList** - list of Email addresses from which emails will be send.
