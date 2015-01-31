# Ada Utility Library

Ada Util is a collection of utility packages for Ada 2005.  Several packages are inspired from Java packages and libraries (Java properties, log4j, listeners, streams, ...)

| About Ada Util | Installation | Features
|----------------|--------------|---------
|[[About Ada Util|about]]|[[Installation]]|[[Features]]

Ada Util is used by:
  * [Ada EL](https://github.com/stcarrez/ada-el/wiki)
  * [Ada ASF](https://github.com/stcarrez/ada-asf/wiki)
  * [AWA](https://github.com/stcarrez/ada-awa/wiki)
  * [Ada Database Objects](https://github.com/stcarrez/ada-ado/wiki)
  * [MAT](https://github.com/stcarrez/mat/wiki)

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