**NOTE:** This documentation will be correct as of version 1.0.4.

## Default logging (java.util.logging)

By default log messages are sent to a `java.util.logging.Logger`. The `Logger` instances are configured to output to the `stderr` console with a format of `{1} {2}:: {5}` where `{1}` is the logger name (starting with com.openhtmltopdf), `{2}` is the log level and `{5}` is the log message. A typical log message is output below:
````
com.openhtmltopdf.load INFO:: Loading font(TestFont) from PDFont supplier now.
````

### Changing the log level

You probably don't want to log at the default INFO level as it will be too verbose. To change the log level for all loggers you can use this code:
````java
        XRLog.general(java.util.logging.Level.INFO, "NEW JVM");
        XRLog.listRegisteredLoggers().forEach(logger -> XRLog.setLevel(logger, java.util.logging.Level.SEVERE));
        XRLog.setLevel("com.openhtmltopdf", java.util.logging.Level.SEVERE);

````

## SLF4J Logging Adapter

## Per run diagnostic consumer

