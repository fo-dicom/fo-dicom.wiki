##Introduction
*fo-dicom* has its own logging abstraction through which it can log information and warning messages.  For example, when codecs are loaded, their names are written through the logger at a debug level.

##Default configuration
If nothing is done, fo-dicom will write its output to the console using its own logging abstraction.

##Logging libraries
Currently there are two pre-built integrations with third-party logging libraries.

###NLog
To configure NLog integration with fo-dicom, simply insert the following code
```
LogManager.Default = new NLogManager();
```

###Serilog
To configure Serilog integration with fo-dicom, simply insert the following code
```
LogManager.Default = new SerilogManager();
```
This will use the global Serilog.Log logger instance.  Alternatively, the `SerilogManager` class' constructor has an override that takes an instance of a Serilog `ILogger`.

An example project providing a sample Serilog configuration, demonstrating integration with Seq, writing to the console and some rolling output files is included in the source.
