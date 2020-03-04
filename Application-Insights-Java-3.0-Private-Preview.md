# Table of contents

* [Overview](#overview)
* [Quick start](#quick-start)
* [Auto-collection of requests, dependencies and logs](#auto-collection-of-requests-dependencies-and-logs)
* [Sending custom telemetry from your application](#sending-custom-telemetry-from-your-application)
* [Upgrading from Application Insights Java SDK 2.x](#upgrading-from-application-insights-java-sdk-2x)

# Overview

One of the major goals of 3.0 is to simplify the onboarding experience.

Adding the Application Insights Java SDK to your application is no longer required, as the 3.0 agent [auto-collects requests, dependencies and logs](#auto-collection-of-requests-dependencies-and-logs) all on its own.

But don't worry, you can still [send custom telemetry from your application](#sending-custom-telemetry-from-your-application) if you wish, and the 3.0 agent will track and correlate it along with the auto-collected telemetry.

# Quick start

### 1. Point the JVM to the agent

Add `-javaagent:path/to/applicationinsights-agent-3.0.0-PRIVATEPREVIEW.jar` to your application's JVM args

_TODO_ add link with additional help for modifying different application servers' JVM args

### 2. Point the agent to your Application Insights resource

Set the environment variable `APPLICATIONINSIGHTS_CONNECTION_STRING`, e.g.

   ```
   export APPLICATIONINSIGHTS_CONNECTION_STRING=InstrumentationKey=00000000-0000-0000-0000-000000000000
   ```

You can find the connection string in your Application Insights resource, e.g.

<img src="https://github.com/trask/docs-work-in-progress/blob/master/connectionstring.png" width="75%">

### 3. That's it!

Now start up your application and go to your Application Insights resource in the Azure portal to see your monitoring data. Note: it may take a few minutes for your monitoring data to show up in the portal.

# Auto-collection of requests, dependencies and logs

The following are auto-collected by the agent:

Requests
* JMS Consumers :hatching_chick:
* Kafka Consumers :hatching_chick:
* Netty/WebFlux :hatching_chick:
* Servlets
* Spring Scheduling :hatching_chick:

Dependencies with distributed trace propagation
* Apache HttpClient and HttpAsyncClient
* gRPC :hatching_chick:
* java.net.HttpURLConnection
* JMS :hatching_chick:
* Kafka :hatching_chick:
* Netty client :hatching_chick:
* OkHttp

Other dependencies
* Cassandra :hatching_chick:
* JDBC
* MongoDB (both async :hatching_chick: and sync)
* Redis (both Lettuce :hatching_chick: and Jedis)

Logs
* java.util.logging :hatching_chick:
* Log4j
* SLF4J/Logback

# Sending custom telemetry from your application

_TODO_

# Upgrading from Application Insights Java SDK 2.x

If you are already using Application Insights Java SDK 2.x in your application, there is no need to remove it, as the 3.0 agent will detect it, and capture and correlate any custom telemetry you are sending via the Java SDK 2.x, while suppressing any auto-collection performed by the Java SDK 2.x in order to prevent duplicate capture.

_Please note_: Java SDK 2.x TelemetryInitializers and TelemetryProcessors will not be run when using the 3.0 agent. If this functionality is important for you, please reach out to the product team (asw-node-java-pr@microsoft.com). We are still designing the replacement for this functionality in the 3.0 agent, and we want to make sure it will cover your use case(s).
