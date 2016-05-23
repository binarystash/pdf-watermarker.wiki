PDFWatermark
===============

pdfwatermark.php

This class defines properties of a watermark


* Class name: PDFWatermark
* Namespace: 





Properties
----------


### $_file

```
private mixed $_file
```





* Visibility: **private**


### $_height

```
private mixed $_height
```





* Visibility: **private**


### $_width

```
private mixed $_width
```





* Visibility: **private**


### $_position

```
private mixed $_position
```





* Visibility: **private**


### $_asBackground

```
private mixed $_asBackground
```





* Visibility: **private**


Methods
-------


### \PDFWatermark::__construct()

```
void PDFWatermark::\PDFWatermark::__construct()(string $file)
```

Creates an instance of the watermark



* Visibility: **public**

#### Arguments

* $file **string** - &lt;ul&gt;
&lt;li&gt;path to the image file&lt;/li&gt;
&lt;/ul&gt;



### \PDFWatermark::_prepareImage()

```
void PDFWatermark::\PDFWatermark::_prepareImage()($file)
```

Configure or check the image's properties



* Visibility: **private**

#### Arguments

* $file **mixed**



### \PDFWatermark::_getImageSize()

```
void PDFWatermark::\PDFWatermark::_getImageSize()($image)
```

Assess the watermark's dimensions



* Visibility: **private**

#### Arguments

* $image **mixed**



### \PDFWatermark::setPosition()

```
void PDFWatermark::\PDFWatermark::setPosition()(string $position)
```

Set the watermark's position



* Visibility: **public**

#### Arguments

* $position **string** - &lt;ul&gt;
&lt;li&gt;&#039;center&#039;,&#039;topright&#039;, &#039;topleft&#039;, &#039;bottomright&#039;, &#039;bottomleft&#039;&lt;/li&gt;
&lt;/ul&gt;



### \PDFWatermark::setAsBackground()

```
void PDFWatermark::\PDFWatermark::setAsBackground()()
```

Apply the watermark below the PDF's content



* Visibility: **public**



### \PDFWatermark::setAsOverlay()

```
void PDFWatermark::\PDFWatermark::setAsOverlay()()
```

Apply the watermark over the PDF's content



* Visibility: **public**



### \PDFWatermark::usedAsBackground()

```
boolean PDFWatermark::\PDFWatermark::usedAsBackground()()
```

Checks if the watermark is used as a background



* Visibility: **public**



### \PDFWatermark::getPosition()

```
string PDFWatermark::\PDFWatermark::getPosition()()
```

Returns the watermark's position



* Visibility: **public**



### \PDFWatermark::getFilePath()

```
string PDFWatermark::\PDFWatermark::getFilePath()()
```

Returns the watermark's file path



* Visibility: **public**



### \PDFWatermark::getHeight()

```
integer PDFWatermark::\PDFWatermark::getHeight()()
```

Returns the watermark's height



* Visibility: **public**



### \PDFWatermark::getWidth()

```
integer PDFWatermark::\PDFWatermark::getWidth()()
```

Returns the watermark's width



* Visibility: **public**


