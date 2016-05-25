This page describes how Enableiot is connected with Apache Gearpump, how application is deployed and communication between each other.

Let's clarify some concepts:

| concept              | description                                                 | language    | source                                     |
|----------------------|-------------------------------------------------------------|-------------|--------------------------------------------|
| Gearpump             | a real-time big data streaming engine                       | Java, Scala |http://gearpump.apache.org             
| Gearpump application | application for Gearpump which describes engine's behaviour | Java        | iotanalytics-gearpump-rule-engine/src      |
| Deployer             | responsible for pushing a Gearpump application to Gearpump  | Python      | iotanalytics-gearpump-rule-engine/deployer |

Gearpump engine needs an application. This app is the part of this project. Since application has to be uploaded via HTTP, we need an application to automatically deploy to Gearpump - this is _deployer_ written in Python.

The deployer reads an environment variables and sends compiled jar application with specific configuration to engine. Afterwards gearpump application starts with configuration provided by deployer, which is needed to communicate with dashboard and hbase. 

There are bash scripts in root directory of project which automates the whole deploying process: _cf-deploy.sh_ for TAP deployment and _local-deploy.sh_ for local deployment. _cf-deploy.sh_ script builds the Gearpump application and pushes the deployer application (with just built JAR) to TAP space as a no-route application which is then executed in the cloud.

Gearpump application communicates with Iot Analytics using dashboard's endpoints and Apache Kafka service (kafka.apache.org). Let's summarize the Gearpump interactions:
* receiving observations sent by devices 
* getting rules
* sending alerts

**Receiving observations sent by devices** are done by consuming data from Kafka. Devices send data to dashboard which then sends data to backend and kafka instance. The Gearpump application reads data from Kafka subscribing specific topic.

**Getting rules** are done by sending GET requests to dashboard.

    POST /v1/api/components/rules
    {
      "status": "string"
    }


**Sending alerts** are done by sending POST request to dashboard:

    POST /v1/api/alerts
    {
      "msgType": "string",
      "data": [
        {
          "ruleId": "string",
          "timestamp": 0,
          "deviceId": "string",
          "naturalLangAlert": "string",
          "alertStatus": "string",
          "conditions": [
            {
              "components": [
                {}
              ]
            }
          ],
          "accountId": "string"
        }
      ]
    }
