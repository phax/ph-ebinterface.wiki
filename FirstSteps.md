Für eine deutsche Version bitte [Erste Schritte](https://github.com/phax/ph-ebinterface/wiki/ErsteSchritte) ansehen

# Prerequisites

  * As a prerequisite you need a Java 1.6 (or higher) JDK.
  * Maven3 is recommended as the building platform.

Maven configuration to use ph-ebinterface out of the box:
```xml
<project ...>
  ...
  <dependencies>
    <dependency>
      <groupId>com.helger</groupId>
      <artifactId>ph-ebinterface</artifactId>
      <version>3.1.0</version>
    </dependency>
  </dependencies>
  ...
</project>
```

# Reading and writing ebInterface invoices

The [example class](https://github.com/phax/ph-ebinterface/blob/master/src/test/java/com/helger/ebinterface/supplementary/wiki/WikiReadWriteENFuncTest.java) shows how to read and/or write ebInterface files in all different versions.


# Validating a signature

To validate XMLDsig signatures on ebInterface invoices you may have a look at the [example class](https://github.com/phax/ph-ebinterface/blob/master/src/test/java/com/helger/ebinterface/supplementary/wiki/WikiSignatureENFuncTest.java) for that.
