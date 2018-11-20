For an English version check [First steps](https://github.com/phax/ph-ebinterface/wiki/FirstSteps) page

# Voraussetzungen

  * Es wird mindestens das Java JDK 1.6 (oder höher) benötigt.
  * Als Build Tool wird Apache Maven3 empfohlen.

Die Maven-Konfiguration muss zur Verwendung von phloc-ebinterface so angepasst werden:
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

# ebInterface Rechnungen lesen und schreiben

Die [Klasse mit Beispiel-Methoden](https://github.com/phax/ph-ebinterface/blob/master/src/test/java/com/helger/ebinterface/supplementary/wiki/WikiReadWriteDEFuncTest.java) zeigt am Besten wie ebInterface Rechnungen am einfachsten gelesen bzw. geschrieben werden kann.

# Signatur validieren

Um die XMLDsig Signatur einer ebInterface Rechnung zu überprüfen kann [die Beispiel-Klasse](https://github.com/phax/ph-ebinterface/blob/master/src/test/java/com/helger/ebinterface/supplementary/wiki/WikiSignatureDEFuncTest.java) heran gezogen werden.
