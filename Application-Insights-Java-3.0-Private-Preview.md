# Table of contents

* [Overview](#overview)
* [Getting started](#getting-started)
* [Auto-collection of requests, dependencies and logs](#auto-collection-of-requests-dependencies-and-logs)
* [Sending custom telemetry from your application](#sending-custom-telemetry-from-your-application)
* [Upgrading from Application Insights Java SDK 2.x](#upgrading-from-application-insights-java-sdk-2x)

# Overview

One of the major goals of 3.0 is to simplify the onboarding experience.

Adding the Application Insights Java SDK to your application is no longer required, as the 3.0 agent [auto-collects requests, dependencies and logs](#auto-collection-of-requests-dependencies-and-logs) all on its own.

But don't worry, you can still [send custom telemetry from your application](#sending-custom-telemetry-from-your-application) if you wish, and the 3.0 agent will track and correlate it along with the auto-collected telemetry.

# Getting started

The minimum steps to get started are now:

1. Add `-javaagent:path/to/applicationinsights-agent-3.0.0-PRIVATEPREVIEW.jar` to your application's JVM args
2. Point this agent to your Application Insights resource

### Modifying your application's JVM args

_TODO_ add link with additional help for modifying different application servers' JVM args

### Point the agent to your Application Insights resource

There are two options to point the agent to your Application Insights resource:

1. Create a file named `ApplicationInsights.json` in the same directory as your `applicationinsights-agent-3.0.0-PRIVATEPREVIEW.jar`, e.g.

   ```
   {
     "connectionString": "InstrumentationKey=00000000-0000-0000-0000-000000000000"
   }
   ```

2. Or setting the environment variable `APPLICATIONINSIGHTS_CONNECTION_STRING`, e.g.

   ```
   export APPLICATIONINSIGHTS_CONNECTION_STRING=InstrumentationKey=00000000-0000-0000-0000-000000000000
   ```

# Auto-collection of requests, dependencies and logs

The following are auto-collected by the agent:

Requests
* JMS Consumers
* Kafka Consumers
* Netty/WebFlux
* Servlets
* Spring Scheduling

Dependencies with distributed trace propagation
* Apache HttpClient and HttpAsyncClient
* gRPC
* java.net.HttpURLConnection
* JMS
* Kafka
* Netty client
* OkHttp

Other dependencies
* Cassandra
* JDBC
* MongoDB (both sync and async)
* Redis (both Jedis and Lettuce)

Logs
* java.util.logging
* Log4j
* SLF4J/Logback

# Sending custom telemetry from your application

_TODO_

# Upgrading from Application Insights Java SDK 2.x

If you are already using Application Insights Java SDK 2.x in your application, there is no need to remove it, as the 3.0 agent will detect it, and capture and correlate any custom telemetry you are sending via the Java SDK 2.x, while suppressing any auto-collection performed by the Java SDK 2.x in order to prevent duplicate capture.

_Please note_: Java SDK 2.x TelemetryInitializers and TelemetryProcessors will not be run when using the 3.0 agent. If this functionality is important for you, please reach out to the product team (Julia and Trask). We are still designing the replacement for this functionality in the 3.0 agent, and we want to make sure it will cover your use case(s).
