Ada Util is a collection of utility packages for Ada 2005.  Several packages are inspired from Java packages and libraries (Java properties, log4j, listeners, streams, ...)

  * [[Util.Measures|Measures]] performs performance measurement of Ada code
  * Several concurrency tools ([[reference counters|ConcurrentCounter]], [[Concurrent Arrays|Util_Concurrent_Arrays]], pools, fifos),
  * [[Util.Log|Log]] implements a simple logging facility close to Log4j
  * [[Util.Properties|Properties ]] allows to manage name/value properties such as Java property and Java bundle files
  * [[Util.Strings.Transforms|String-Transforms]] defines various string transformations functions and procedures
  * [[Util.Streams|Streams]] implements a Java-like stream composing framework (raw, files, buffered, pipes)
  * [[Util.Streams.Pipes|Pipes]] and process launch are supported on Unix and Windows platforms.
  * [[Util.Serialize|Serialization]] provides a framework to serialize a CSV, JSON or an XML content directly into some Ada records.
  * [[Util.Encoders|Encoders]] defines a generic framework to encode and decode streams in various encoding formats (BASE16, BASE64, SHA1, HMAC-SHA1).
  * [[Util.Beans|AdaBeans]] brings an Ada Bean framework with mechanisms inspired from the Java Beans.
  * [[Util.Listeners|Util_Listeners]] implements a multi-task safe listener and observer design pattern using generic packages
  * [[Util.Http|Util_Http]] package defines a portable HTTP API on top of [AWS](http://libre.adacore.com/tools/aws/) or [Curl](http://curl.haxx.se/libcurl/).

Ada Util also provides a XUnit test utility library that helps in writing Ada unit tests
on top of both [Aunit and Ahven](http://blog.vacs.fr/index.php?post/2011/11/27/Aunit-vs-Ahven).  The [Ahven](http://ahven.stronglytyped.org/) framework is included in Ada Util sources.  The [Aunit](http://libre.adacore.com/libre/tools/aunit/) framework must be downloaded separately. 

