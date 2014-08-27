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
}}}

# ebInterface 3.0 Rechnungen lesen

Um eine ebInterface 3.0 Rechnung aus einer Datei zu lesen:
```java
  /**
   * Lese eine ebInterface 3.0 Rechnung aus einer Datei.
   * 
   * @param aFile
   *        Die Datei aus der die Rechnung gelesen werden soll. Darf nicht null
   *        sein.
   * @return Die gelesene Rechnung.
   * @throws IllegalArgumentException
   *         Falls der Inhalt der Datei keine gültige ebInterface 3.0 Rechnung
   *         ist
   */
  @Nonnull
  public com.helger.ebinterface.v30.Ebi30InvoiceType readEbInterface30 (@Nonnull final java.io.File aFile)
  {
    final com.helger.ebinterface.v30.Ebi30InvoiceType aInvoice = new com.helger.ebinterface.EbInterface30Marshaller ().read (aFile);
    if (aInvoice == null)
      throw new IllegalArgumentException ("Die angebene Datei ist kein valides ebInterface 3.0 Dokument. Auf der Konsole befinden sich die Details.");
    return aInvoice;
  }
```

Um eine ebInterface 3.0 Rechnung aus einem existierenden DOM Knoten zu lesen:
```java
  /**
   * Lese eine ebInterface 3.0 Rechnung aus einem XML DOM Knoten.
   * 
   * @param aNode
   *        Der existierende DOM Knoten. Darf nicht null sein.
   * @return Die gelesene Rechnung.
   * @throws IllegalArgumentException
   *         Falls der Inhalt des DOM Knotens keine gültige ebInterface 3.0
   *         Rechnung ist
   */
  @Nonnull
  public com.helger.ebinterface.v30.Ebi30InvoiceType readEbInterface30 (@Nonnull final org.w3c.dom.Node aNode)
  {
    final com.helger.ebinterface.v30.Ebi30InvoiceType aInvoice = new com.helger.ebinterface.EbInterface30Marshaller ().read (aNode);
    if (aInvoice == null)
      throw new IllegalArgumentException ("Der angegebene DOM Knoten ist kein valides ebInterface 3.0 Dokument. Auf der Konsole befinden sich die Details.");
    return aInvoice;
  }
```

# ebInterface 3.0.2 Rechnungen lesen

Um eine ebInterface 3.0.2 Rechnung aus einer Datei zu lesen:
```java
  /**
   * Lese eine ebInterface 3.0.2 Rechnung aus einer Datei.
   * 
   * @param aFile
   *        Die Datei aus der die Rechnung gelesen werden soll. Darf nicht null
   *        sein.
   * @return Die gelesene Rechnung.
   * @throws IllegalArgumentException
   *         Falls der Inhalt der Datei keine gültige ebInterface 3.0.2 Rechnung
   *         ist
   */
  @Nonnull
  public com.helger.ebinterface.v302.Ebi302InvoiceType readEbInterface302 (@Nonnull final java.io.File aFile)
  {
    final com.helger.ebinterface.v302.Ebi302InvoiceType aInvoice = new com.helger.ebinterface.EbInterface302Marshaller ().read (aFile);
    if (aInvoice == null)
      throw new IllegalArgumentException ("Die angebene Datei ist kein valides ebInterface 3.0.2 Dokument. Auf der Konsole befinden sich die Details.");
    return aInvoice;
  }
```

Um eine ebInterface 3.0.2 Rechnung aus einem existierenden DOM Knoten zu lesen:
```java
  /**
   * Lese eine ebInterface 3.0.2 Rechnung aus einem XML DOM Knoten.
   * 
   * @param aNode
   *        Der existierende DOM Knoten. Darf nicht null sein.
   * @return Die gelesene Rechnung.
   * @throws IllegalArgumentException
   *         Falls der Inhalt des DOM Knotens keine gültige ebInterface 3.0.2
   *         Rechnung ist
   */
  @Nonnull
  public com.helger.ebinterface.v302.Ebi302InvoiceType readEbInterface302 (@Nonnull final org.w3c.dom.Node aNode)
  {
    final com.helger.ebinterface.v302.Ebi302InvoiceType aInvoice = new com.helger.ebinterface.EbInterface302Marshaller ().read (aNode);
    if (aInvoice == null)
      throw new IllegalArgumentException ("Der angegebene DOM Knoten ist kein valides ebInterface 3.0.2 Dokument. Auf der Konsole befinden sich die Details.");
    return aInvoice;
  }
```

# ebInterface 4.0 Rechnungen lesen

Um eine ebInterface 4.0 Rechnung aus einer Datei zu lesen:
```java
  /**
   * Lese eine ebInterface 4.0 Rechnung aus einer Datei.
   * 
   * @param aFile
   *        Die Datei aus der die Rechnung gelesen werden soll. Darf nicht null
   *        sein.
   * @return Die gelesene Rechnung.
   * @throws IllegalArgumentException
   *         Falls der Inhalt der Datei keine gültige ebInterface 4.0 Rechnung
   *         ist
   */
  @Nonnull
  public com.helger.ebinterface.v40.Ebi40InvoiceType readEbInterface40 (@Nonnull final java.io.File aFile)
  {
    final com.helger.ebinterface.v40.Ebi40InvoiceType aInvoice = new com.helger.ebinterface.EbInterface40Marshaller ().read (aFile);
    if (aInvoice == null)
      throw new IllegalArgumentException ("Die angebene Datei ist kein valides ebInterface 4.0 Dokument. Auf der Konsole befinden sich die Details.");
    return aInvoice;
  }
```

Um eine ebInterface 4.0 Rechnung aus einem existierenden DOM Knoten zu lesen:
```java
  /**
   * Lese eine ebInterface 4.0 Rechnung aus einem XML DOM Knoten.
   * 
   * @param aNode
   *        Der existierende DOM Knoten. Darf nicht null sein.
   * @return Die gelesene Rechnung.
   * @throws IllegalArgumentException
   *         Falls der Inhalt des DOM Knotens keine gültige ebInterface 4.0
   *         Rechnung ist
   */
  @Nonnull
  public com.helger.ebinterface.v40.Ebi40InvoiceType readEbInterface40 (@Nonnull final org.w3c.dom.Node aNode)
  {
    final com.helger.ebinterface.v40.Ebi40InvoiceType aInvoice = new com.helger.ebinterface.EbInterface40Marshaller ().read (aNode);
    if (aInvoice == null)
      throw new IllegalArgumentException ("Der angegebene DOM Knoten ist kein valides ebInterface 4.0 Dokument. Auf der Konsole befinden sich die Details.");
    return aInvoice;
  }
```

# ebInterface 3.0 Rechnung schreiben

Um eine ebInterface 3.0 Rechnung auf die Platte zu schreiben:
```java
  /**
   * Schreibt die angegebene ebInterface 3.0 Rechnung in die angegebene Datei.
   * 
   * @param aInvoice
   *        Die zu schreibende Rechnung. Darf nicht null sein.
   * @param aFile
   *        Die Zieldatei in die geschrieben werden soll. Darf nicht null sein.
   * @throws IllegalArgumentException
   *         Falls der Inhalt der Rechnung ungültig ist und die Rechnung daher
   *         nicht auf die Platte geschrieben werden kann.
   */
  @Nonnull
  public void writeEbInterface30File (@Nonnull final com.helger.ebinterface.v30.Ebi30InvoiceType aInvoice,
                                      @Nonnull final java.io.File aFile)
  {
    if (new com.helger.ebinterface.EbInterface30Marshaller ().write (aInvoice, aFile).isFailure ())
      throw new IllegalArgumentException ("Die angebene Rechnung ist keine valide ebInterface 3.0 Rechnung. Auf der Konsole befinden sich die Details.");
  }
 IllegalArgumentException ("Die angebene Rechnung ist keine valide ebInterface 3.0 Rechnung. Auf der Konsole befinden sich die Details.");
  }
```

Um eine ebInterface 3.0 Rechnung in ein XML DOM Dokument umzuwandeln:
```java
  /**
   * Konvertiert die angegebene ebInterface 3.0 Rechnung in ein XML DOM
   * Dokument.
   * 
   * @param aInvoice
   *        Die zu schreibende Rechnung. Darf nicht null sein.
   * @throws IllegalArgumentException
   *         Falls der Inhalt der Rechnung ungültig ist und die Rechnung daher
   *         nicht in einen XML DOM Knoten umgewandelt werden kann.
   */
  @Nonnull
  public org.w3c.dom.Document getEbInterface30Document (@Nonnull final com.helger.ebinterface.v30.Ebi30InvoiceType aInvoice)
  {
    final org.w3c.dom.Document ret = new com.helger.ebinterface.EbInterface30Marshaller ().write (aInvoice);
    if (ret == null)
      throw new IllegalArgumentException ("Die angebene Rechnung ist keine valide ebInterface 3.0 Rechnung. Auf der Konsole befinden sich die Details.");
    return ret;
  }
```

# ebInterface 3.0.2 Rechnung schreiben

Um eine ebInterface 3.0.2 Rechnung auf die Platte zu schreiben:
```java
  /**
   * Schreibt die angegebene ebInterface 3.0.2 Rechnung in die angegebene Datei.
   * 
   * @param aInvoice
   *        Die zu schreibende Rechnung. Darf nicht null sein.
   * @param aFile
   *        Die Zieldatei in die geschrieben werden soll. Darf nicht null sein.
   * @throws IllegalArgumentException
   *         Falls der Inhalt der Rechnung ungültig ist und die Rechnung daher
   *         nicht auf die Platte geschrieben werden kann.
   */
  @Nonnull
  public void writeEbInterface302File (@Nonnull final com.helger.ebinterface.v302.Ebi302InvoiceType aInvoice,
                                       @Nonnull final java.io.File aFile)
  {
    if (new com.helger.ebinterface.EbInterface302Marshaller ().write (aInvoice, aFile).isFailure ())
      throw new IllegalArgumentException ("Die angebene Rechnung ist keine valide ebInterface 3.0.2 Rechnung. Auf der Konsole befinden sich die Details.");
  }

```

Um eine ebInterface 3.0.2 Rechnung in ein XML DOM Dokument umzuwandeln:
```java
  /**
   * Konvertiert die angegebene ebInterface 3.0.2 Rechnung in ein XML DOM
   * Dokument.
   * 
   * @param aInvoice
   *        Die zu schreibende Rechnung. Darf nicht null sein.
   * @throws IllegalArgumentException
   *         Falls der Inhalt der Rechnung ungültig ist und die Rechnung daher
   *         nicht in einen XML DOM Knoten umgewandelt werden kann.
   */
  @Nonnull
  public org.w3c.dom.Document getEbInterface302Document (@Nonnull final com.helger.ebinterface.v302.Ebi302InvoiceType aInvoice)
  {
    final org.w3c.dom.Document ret = new com.helger.ebinterface.EbInterface302Marshaller ().write (aInvoice);
    if (ret == null)
      throw new IllegalArgumentException ("Die angebene Rechnung ist keine valide ebInterface 3.0.2 Rechnung. Auf der Konsole befinden sich die Details.");
    return ret;
  }
```

# ebInterface 4.0 Rechnung schreiben

Um eine ebInterface 4.0 Rechnung auf die Platte zu schreiben:
```java
  /**
   * Schreibt die angegebene ebInterface 4.0 Rechnung in die angegebene Datei.
   * 
   * @param aInvoice
   *        Die zu schreibende Rechnung. Darf nicht null sein.
   * @param aFile
   *        Die Zieldatei in die geschrieben werden soll. Darf nicht null sein.
   * @throws IllegalArgumentException
   *         Falls der Inhalt der Rechnung ungültig ist und die Rechnung daher
   *         nicht auf die Platte geschrieben werden kann.
   */
  @Nonnull
  public void writeEbInterface40File (@Nonnull final com.helger.ebinterface.v40.Ebi40InvoiceType aInvoice,
                                      @Nonnull final java.io.File aFile)
  {
    if (new com.helger.ebinterface.EbInterface40Marshaller ().write (aInvoice, aFile).isFailure ())
      throw new IllegalArgumentException ("Die angebene Rechnung ist keine valide ebInterface 4.0 Rechnung. Auf der Konsole befinden sich die Details.");
  }
```

Um eine ebInterface 4.0 Rechnung in ein XML DOM Dokument umzuwandeln:
```java
  /**
   * Konvertiert die angegebene ebInterface 4.0 Rechnung in ein XML DOM
   * Dokument.
   * 
   * @param aInvoice
   *        Die zu schreibende Rechnung. Darf nicht null sein.
   * @throws IllegalArgumentException
   *         Falls der Inhalt der Rechnung ungültig ist und die Rechnung daher
   *         nicht in einen XML DOM Knoten umgewandelt werden kann.
   */
  @Nonnull
  public org.w3c.dom.Document getEbInterface40Document (@Nonnull final com.helger.ebinterface.v40.Ebi40InvoiceType aInvoice)
  {
    final org.w3c.dom.Document ret = new com.helger.ebinterface.EbInterface40Marshaller ().write (aInvoice);
    if (ret == null)
      throw new IllegalArgumentException ("Die angebene Rechnung ist keine valide ebInterface 4.0 Rechnung. Auf der Konsole befinden sich die Details.");
    return ret;
  }
```

# Signatur validieren

Um die XMLDsig Signatur einer ebInterface Rechnung zu überprüfen:
```java
 /**
   * Überprüfe die XML Signatur des angegebenen Dokuments
   * 
   * @param aDoc
   *        Das existierende XML DOM Dokument mit der zu überprüfenden Signatur.
   *        Darf nicht null sein.
   * @return true wenn entweder keine Signatur enthalten ist oder wenn eine
   *         gültige Signatur enthalten ist. false wird nur dann zurückgeliefert
   *         wenn eine Signatur enthalten ist, und diese ungültig ist.
   */
  @Nonnull
  public boolean hasSignatureAndIsValid (@Nonnull final org.w3c.dom.Document aDoc)
  {
    if (!com.helger.xmldsig.XMLDSigValidator.containsSignature (aDoc))
    {
      // Dokument enthält keine Signatur
      return true;
    }
    // Dokument enthält eine Signatur
    try
    {
      final com.helger.xmldsig.XMLDSigValidationResult aSVR = com.helger.xmldsig.XMLDSigValidator.validateSignature (aDoc);
      if (aSVR.isValid ())
      {
        // Enthaltene Signatur is valide
        return true;
      }
      // Enthaltene Signatur is NICHT valide
      if (!aSVR.getInvalidReferenceIndices ().isEmpty ())
        System.out.println ("Die folgenden Reference Indizes sind ungültig: " + aSVR.getInvalidReferenceIndices ());
    }
    catch (final javax.xml.crypto.dsig.XMLSignatureException e)
    {
      System.err.println ("Fehler beim Überprüfen der XMLDsig");
      e.printStackTrace (System.err);
    }
    return false;
  }
```
