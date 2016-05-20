Welcome to the dp-gearpump-rule-engine wiki!

Observations are sent by devices which has an agent preinstalled. Devices have components which measure something and pass values to the agent, which then sends data to the system.

Alerts are system reactions to received data. They are predefined in rules by system users. 

The rule describes the state of the environment for which gearpump should send a notification. For example: the user wants to have a notification when temperature exceeds 100 degrees, so he creates a rule with condition: _Temperature basic greater than 100_ . The rule is saved by dashboard and later on fetched by Gearpump application, which is then aware of provided condition and sends alert if condition is fulfilled (in this example, when temperature value sent by specified device is greater than 100). 

Rules consist of one or more conditions. They can be various types: basic, time or statistic. The differences between them are described on next page.

![](https://github.com/enableiot/iotanalytics-gearpump-rule-engine/wiki/img/alerts-flow.png)
[Full resolution](https://github.com/enableiot/iotanalytics-gearpump-rule-engine/wiki/img/alerts-flow.png)

The system flow goes as follows: 
 
1. Users define rules using web user interface or directly REST API (which can be used by derivative applications)
1. Rules are fetched and processed by rule engine (actually _Gearpump_) which takes ~10 seconds.
1. Devices defined in the system send observations (_data_ in the picture)
1. Observations go to rule engine which processes data on-the-fly.
1. If data matches rules, Gearpump triggers alerts to system.
1. System sends predefined: email notifications, requests to HTTP endpoints or device controls as a reaction to alert.
1. Alerts can be fetched by using REST API and can be seen in dashboard UI.

Rules and conditions of which rules consist are described on page _Rules_

The interaction between rule engine and Iot Analytics is described on page _Gearpump and Enableiot_
