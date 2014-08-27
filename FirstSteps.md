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

# Reading ebInterface 3.0 invoices

To read an ebInterface 3.0 invoice from disk try the following example:
```java
  /**
   * Read an ebInterface 3.0 invoice from the specified file.
   * 
   * @param aFile
   *        The file to read the invoice from. May not be null.
   * @return The read invoice object.
   * @throws IllegalArgumentException
   *         If the content of the passed file is no valid ebInterface document
   */
  @Nonnull
  public com.helger.ebinterface.v30.Ebi30InvoiceType readEbInterface30 (@Nonnull final java.io.File aFile)
  {
    final com.helger.ebinterface.v30.Ebi30InvoiceType aInvoice = new com.helger.ebinterface.EbInterface30Marshaller ().read (aFile);
    if (aInvoice == null)
      throw new IllegalArgumentException ("The passed file is not a valid ebInterface 3.0 document. See the console for details.");
    return aInvoice;
  }
```

To read an ebInterface 3.0 invoice from an existing DOM node try the following example:
```java
  /**
   * Read an ebInterface 3.0 invoice from the specified XML node.
   * 
   * @param aNode
   *        The existing XML node to read the invoice from. May not be null.
   * @return The read invoice object.
   * @throws IllegalArgumentException
   *         If the content of the passed DOM node is no valid ebInterface
   *         document
   */
  @Nonnull
  public com.helger.ebinterface.v30.Ebi30InvoiceType readEbInterface30 (@Nonnull final org.w3c.dom.Node aNode)
  {
    final com.helger.ebinterface.v30.Ebi30InvoiceType aInvoice = new com.helger.ebinterface.EbInterface30Marshaller ().read (aNode);
    if (aInvoice == null)
      throw new IllegalArgumentException ("The passed DOM node is not a valid ebInterface 3.0 document. See the console for details.");
    return aInvoice;
  }
```
# Reading ebInterface 3.0.2 invoices

To read an ebInterface 3.0.2 invoice from disk try the following example:
```java
  /**
   * Read an ebInterface 3.0.2 invoice from the specified file.
   * 
   * @param aFile
   *        The file to read the invoice from. May not be null.
   * @return The read invoice object.
   * @throws IllegalArgumentException
   *         If the content of the passed file is no valid ebInterface document
   */
  @Nonnull
  public com.helger.ebinterface.v302.Ebi302InvoiceType readEbInterface302 (@Nonnull final java.io.File aFile)
  {
    final com.helger.ebinterface.v302.Ebi302InvoiceType aInvoice = new com.helger.ebinterface.EbInterface302Marshaller ().read (aFile);
    if (aInvoice == null)
      throw new IllegalArgumentException ("The passed file is not a valid ebInterface 3.0.2 document. See the console for details.");
    return aInvoice;
  }
```

To read an ebInterface 3.0.2 invoice from an existing DOM node try the following example:
```java
  /**
   * Read an ebInterface 3.0.2 invoice from the specified XML node.
   * 
   * @param aNode
   *        The existing XML node to read the invoice from. May not be null.
   * @return The read invoice object.
   * @throws IllegalArgumentException
   *         If the content of the passed DOM node is no valid ebInterface
   *         document
   */
  @Nonnull
  public com.helger.ebinterface.v302.Ebi302InvoiceType readEbInterface302 (@Nonnull final org.w3c.dom.Node aNode)
  {
    final com.helger.ebinterface.v302.Ebi302InvoiceType aInvoice = new com.helger.ebinterface.EbInterface302Marshaller ().read (aNode);
    if (aInvoice == null)
      throw new IllegalArgumentException ("The passed DOM node is not a valid ebInterface 3.0.2 document. See the console for details.");
    return aInvoice;
  }
```

# Reading ebInterface 4.0 invoices

To read an ebInterface 4.0 invoice from disk try the following example:
```java
  /**
   * Read an ebInterface 4.0 invoice from the specified file.
   * 
   * @param aFile
   *        The file to read the invoice from. May not be null.
   * @return The read invoice object.
   * @throws IllegalArgumentException
   *         If the content of the passed file is no valid ebInterface document
   */
  @Nonnull
  public com.helger.ebinterface.v40.Ebi40InvoiceType readEbInterface40 (@Nonnull final java.io.File aFile)
  {
    final com.helger.ebinterface.v40.Ebi40InvoiceType aInvoice = new com.helger.ebinterface.EbInterface40Marshaller ().read (aFile);
    if (aInvoice == null)
      throw new IllegalArgumentException ("The passed file is not a valid ebInterface 4.0 document. See the console for details.");
    return aInvoice;
  }
```

To read an ebInterface 4.0 invoice from an existing DOM node try the following example:
```java
  /**
   * Read an ebInterface 4.0 invoice from the specified XML node.
   * 
   * @param aNode
   *        The existing XML node to read the invoice from. May not be null.
   * @return The read invoice object.
   * @throws IllegalArgumentException
   *         If the content of the passed DOM node is no valid ebInterface
   *         document
   */
  @Nonnull
  public com.helger.ebinterface.v40.Ebi40InvoiceType readEbInterface40 (@Nonnull final org.w3c.dom.Node aNode)
  {
    final com.helger.ebinterface.v40.Ebi40InvoiceType aInvoice = new com.helger.ebinterface.EbInterface40Marshaller ().read (aNode);
    if (aInvoice == null)
      throw new IllegalArgumentException ("The passed DOM node is not a valid ebInterface 4.0 document. See the console for details.");
    return aInvoice;
  }
```

# Writing ebInterface 3.0 invoices

To write an ebInterface 3.0 invoice to disk try the following example:
```java
  /**
   * Write the passed ebInterface 3.0 invoice to the specified file.
   * 
   * @param aInvoice
   *        The invoice to be written. May not be null.
   * @param aFile
   *        The file to read the invoice from. May not be null.
   * @throws IllegalArgumentException
   *         If the content of the passed invoice is incomplete and cannot be
   *         written to the file
   */
  @Nonnull
  public void writeEbInterface30File (@Nonnull final com.helger.ebinterface.v30.Ebi30InvoiceType aInvoice,
                                      @Nonnull final java.io.File aFile)
  {
    if (new com.helger.ebinterface.EbInterface30Marshaller ().write (aInvoice, aFile).isFailure ())
      throw new IllegalArgumentException ("The passed invoice is not a valid ebInterface 3.0 invoice. See the console for details.");
  }
```

To convert an ebInterface 3.0 invoice to a DOM document try the following example:
```java
  /**
   * Convert the passed ebInterface 3.0 invoice to an XML document.
   * 
   * @param aInvoice
   *        The invoice to be written. May not be null.
   * @throws IllegalArgumentException
   *         If the content of the passed invoice is incomplete and cannot be
   *         converted to XML
   */
  @Nonnull
  public org.w3c.dom.Document getEbInterface30Document (@Nonnull final com.helger.ebinterface.v30.Ebi30InvoiceType aInvoice)
  {
    final org.w3c.dom.Document ret = new com.helger.ebinterface.EbInterface30Marshaller ().write (aInvoice);
    if (ret == null)
      throw new IllegalArgumentException ("The passed invoice is not a valid ebInterface 3.0 invoice. See the console for details.");
    return ret;
  }
```

# Writing ebInterface 3.0.2 invoices

To write an ebInterface 3.0.2 invoice to disk try the following example:
```java
  /**
   * Write the passed ebInterface 3.0.2 invoice to the specified file.
   * 
   * @param aInvoice
   *        The invoice to be written. May not be null.
   * @param aFile
   *        The file to read the invoice from. May not be null.
   * @throws IllegalArgumentException
   *         If the content of the passed invoice is incomplete and cannot be
   *         written to the file
   */
  @Nonnull
  public void writeEbInterface302File (@Nonnull final com.helger.ebinterface.v302.Ebi302InvoiceType aInvoice,
                                       @Nonnull final java.io.File aFile)
  {
    if (new com.helger.ebinterface.EbInterface302Marshaller ().write (aInvoice, aFile).isFailure ())
      throw new IllegalArgumentException ("The passed invoice is not a valid ebInterface 3.0.2 invoice. See the console for details.");
  }
```

To convert an ebInterface 3.0.2 invoice to a DOM document try the following example:
```java
  /**
   * Convert the passed ebInterface 3.0.2 invoice to an XML document.
   * 
   * @param aInvoice
   *        The invoice to be written. May not be null.
   * @throws IllegalArgumentException
   *         If the content of the passed invoice is incomplete and cannot be
   *         converted to XML
   */
  @Nonnull
  public org.w3c.dom.Document getEbInterface302Document (@Nonnull final com.helger.ebinterface.v302.Ebi302InvoiceType aInvoice)
  {
    final org.w3c.dom.Document ret = new com.helger.ebinterface.EbInterface302Marshaller ().write (aInvoice);
    if (ret == null)
      throw new IllegalArgumentException ("The passed invoice is not a valid ebInterface 3.0.2 invoice. See the console for details.");
    return ret;
  }
```

# Writing ebInterface 4.0 invoices

To write an ebInterface 4.0 invoice to disk try the following example:
```java
  /**
   * Write the passed ebInterface 4.0 invoice to the specified file.
   * 
   * @param aInvoice
   *        The invoice to be written. May not be null.
   * @param aFile
   *        The file to read the invoice from. May not be null.
   * @throws IllegalArgumentException
   *         If the content of the passed invoice is incomplete and cannot be
   *         written to the file
   */
  @Nonnull
  public void writeEbInterface40File (@Nonnull final com.helger.ebinterface.v40.Ebi40InvoiceType aInvoice,
                                      @Nonnull final java.io.File aFile)
  {
    if (new com.helger.ebinterface.EbInterface40Marshaller ().write (aInvoice, aFile).isFailure ())
      throw new IllegalArgumentException ("The passed invoice is not a valid ebInterface 4.0 invoice. See the console for details.");
  }
```

To convert an ebInterface 4.0 invoice to a DOM document try the following example:
```java
  /**
   * Convert the passed ebInterface 4.0 invoice to an XML document.
   * 
   * @param aInvoice
   *        The invoice to be written. May not be null.
   * @throws IllegalArgumentException
   *         If the content of the passed invoice is incomplete and cannot be
   *         converted to XML
   */
  @Nonnull
  public org.w3c.dom.Document getEbInterface40Document (@Nonnull final com.helger.ebinterface.v40.Ebi40InvoiceType aInvoice)
  {
    final org.w3c.dom.Document ret = new com.helger.ebinterface.EbInterface40Marshaller ().write (aInvoice);
    if (ret == null)
      throw new IllegalArgumentException ("The passed invoice is not a valid ebInterface 4.0 invoice. See the console for details.");
    return ret;
  }
```

# Validating a signature

To validate the XML DSig signature of a DOM document try the following example:
```java
  /**
   * Verify the XML signature of a document
   * 
   * @param aDoc
   *        The existing XML document to validate the signature. May not be
   *        null.
   * @return true if no signature is contained, or if a signature is contained
   *         and valid. false only is a signature is contained and invalid
   */
  @Nonnull
  public boolean hasSignatureAndIsValid (@Nonnull final org.w3c.dom.Document aDoc)
  {
    if (!com.helger.xmldsig.XMLDSigValidator.containsSignature (aDoc))
    {
      // Document does not contain a signature
      return true;
    }
    // Document contains a signature
    try
    {
      final com.helger.xmldsig.XMLDSigValidationResult aSVR = com.helger.xmldsig.XMLDSigValidator.validateSignature (aDoc);
      if (aSVR.isValid ())
      {
        // Signature contained and valid
        return true;
      }
      // Signature contained but invalid
      if (!aSVR.getInvalidReferenceIndices ().isEmpty ())
        System.out.println ("The following reference indices are invalid: " + aSVR.getInvalidReferenceIndices ());
    }
    catch (final javax.xml.crypto.dsig.XMLSignatureException e)
    {
      System.err.println ("Error validating XMLDsig");
      e.printStackTrace (System.err);
    }
    return false;
  }
```
