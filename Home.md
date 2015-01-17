Ada Util is a collection of utility packages for Ada 2005.  Several packages are inspired from Java packages and libraries (Java properties, log4j, listeners, streams, ...)

| About Ada Util | Installation | Features
|----------------|--------------|---------
|[[About Ada Util|about]]|[[Installation]]|[[Features]]

  * [[Util.Measures|Measures]] performs performance measurement of Ada code
  * Several concurrency tools ([ConcurrentCounter reference counters], [Util_Concurrent_Arrays Concurrent Arrays], pools, fifos),
  * [[Util.Log|Log]] implements a simple logging facility close to Log4j
  * [[Util.Properties|Properties ]] allows to manage name/value properties such as Java property and Java bundle files
  * [[Util.Strings.Transforms|StringTransforms]] defines various string transformations functions and procedures
  * [[Util.Streams|Streams]] implements a Java-like stream composing framework (raw, files, buffered, pipes)
  * [[Util.Streams.Pipes|Pipes]] and process launch are supported on Unix and Windows platforms.
  * [[Util.Serialize|Serialization]] provides a framework to serialize a CSV, JSON or an XML content directly into some Ada records.
  * [[Util.Encoders|Encoders]] defines a generic framework to encode and decode streams in various encoding formats (BASE16, BASE64, SHA1, HMAC-SHA1).
  * [[Util.Beans|AdaBeans]] brings an Ada Bean framework with mechanisms inspired from the Java Beans.
  * [[Util.Listeners|Util_Listeners]] implements a multi-task safe listener and observer design pattern using generic packages
  * [[Util.Http|Util_Http]] package defines a portable HTTP API on top of [http://libre.adacore.com/tools/aws/ AWS] or [http://curl.haxx.se/libcurl/ Curl].

Ada Util also provides a XUnit test utility library that helps in writing Ada unit tests
on top of both [Aunit and Ahven](http://blog.vacs.fr/index.php?post/2011/11/27/Aunit-vs-Ahven).  The [Ahven](http://ahven.stronglytyped.org/) framework is included in Ada Util sources.  The [Aunit](http://libre.adacore.com/libre/tools/aunit/) framework must be downloaded separately. 


Ada Util is used by:
  * [http://code.google.com/p/ada-el Ada EL]
  * [http://code.google.com/p/ada-asf/ Ada ASF]
  * [http://code.google.com/p/ada-ado Ada Database Objects]

## NEWS

Version 1.7.1 released on Jul 2014 is available http://download.vacs.fr/ada-util/ada-util-1.7.1.tar.gz

  * Fix minor configuration issue with GNAT 2014
  * Fix concurrent issues in facelet and session cache implementation

Version 1.7 released on Feb 2014 is available http://download.vacs.fr/ada-util/ada-util-1.7.0.tar.gz
  * Added a text and string builder
  * Added date helper operations to get the start of day, week or month time
  * Support XmlAda 2013
  * Added Objects.Datasets to provide list beans (lists of row/column objects)
  * Added support for shared library loading
  * Support for the creation of Debian packages
  * Update Ahven integration to 2.3
  * New option -r `<test>` option for the unit test harness to execute a single test
  * Port on FreeBSD

[NEWS Older news]

## Build

Build with the following commands:

...
   ./configure
   make
...

The samples can be built using:
...
   gnatmake -Psamples
...   
   
The unit tests are built using (you will need Aunit):
...
   gnatmake -Ptests
...

And unit tests are executed with:
...
   bin/util_harness
...

## Installation

The installation on Ubuntu or Debian-based system is possible by using
the *install* target:
...
   sudo make install
...

## Notes

  * On NetBSD 5.1, you have to use *gmake* to build the package.
  * The process creation has been tested on Linux, NetBSD and Windows.  Porting to Mac OS/X has not yet been tested but it should be quite simple.
  * If AUnit is not available, you can configure Ada Util to use the integrated Ahven package.  For this, use the following configure command:

...
   ./configure --enable-ahven
...