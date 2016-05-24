PDFWatermark
===============

pdfwatermark.php

This class defines properties of a watermark


* Class name: PDFWatermark
* Namespace: 





Properties
----------


### $_file

    private mixed $_file





* Visibility: **private**


### $_height

    private mixed $_height





* Visibility: **private**


### $_width

    private mixed $_width





* Visibility: **private**


### $_position

    private mixed $_position





* Visibility: **private**


### $_asBackground

    private mixed $_asBackground





* Visibility: **private**


Methods
-------


### __construct

    void PDFWatermark::__construct(string $file)

Creates an instance of the watermark



* Visibility: **public**


#### Arguments
* $file **string** - &lt;ul&gt;
&lt;li&gt;path to the image file&lt;/li&gt;
&lt;/ul&gt;



### _prepareImage

    void PDFWatermark::_prepareImage($file)

Configure or check the image's properties



* Visibility: **private**


#### Arguments
* $file **mixed**



### _getImageSize

    void PDFWatermark::_getImageSize($image)

Assess the watermark's dimensions



* Visibility: **private**


#### Arguments
* $image **mixed**



### setPosition

    void PDFWatermark::setPosition(string $position)

Set the watermark's position



* Visibility: **public**


#### Arguments
* $position **string** - &lt;ul&gt;
&lt;li&gt;&#039;center&#039;,&#039;topright&#039;, &#039;topleft&#039;, &#039;bottomright&#039;, &#039;bottomleft&#039;&lt;/li&gt;
&lt;/ul&gt;



### setAsBackground

    void PDFWatermark::setAsBackground()

Apply the watermark below the PDF's content



* Visibility: **public**




### setAsOverlay

    void PDFWatermark::setAsOverlay()

Apply the watermark over the PDF's content



* Visibility: **public**




### usedAsBackground

    boolean PDFWatermark::usedAsBackground()

Checks if the watermark is used as a background



* Visibility: **public**




### getPosition

    string PDFWatermark::getPosition()

Returns the watermark's position



* Visibility: **public**




### getFilePath

    string PDFWatermark::getFilePath()

Returns the watermark's file path



* Visibility: **public**




### getHeight

    integer PDFWatermark::getHeight()

Returns the watermark's height



* Visibility: **public**




### getWidth

    integer PDFWatermark::getWidth()

Returns the watermark's width



* Visibility: **public**



