PDFWatermarker
===============






* Class name: PDFWatermarker
* Namespace: 





Properties
----------


### $_originalPdf

```
private mixed $_originalPdf
```





* Visibility: **private**


### $_newPdf

```
private mixed $_newPdf
```





* Visibility: **private**


### $_tempPdf

```
private mixed $_tempPdf
```





* Visibility: **private**


### $_watermark

```
private mixed $_watermark
```





* Visibility: **private**


### $_startPage

```
private mixed $_startPage
```





* Visibility: **private**


### $_endPage

```
private mixed $_endPage
```





* Visibility: **private**


Methods
-------


### \PDFWatermarker::__construct()

```
void PDFWatermarker::\PDFWatermarker::__construct()($originalPdf, $newPdf, mixed $watermark)
```

Creates an instance of the watermarker



* Visibility: **public**

#### Arguments

* $originalPdf **mixed**
* $newPdf **mixed**
* $watermark **mixed** - &lt;p&gt;Watermark - watermark object&lt;/p&gt;



### \PDFWatermarker::_validateAssets()

```
void PDFWatermarker::\PDFWatermarker::_validateAssets()()
```

Ensures that the watermark and the PDF file are valid



* Visibility: **private**



### \PDFWatermarker::_updatePDF()

```
void PDFWatermarker::\PDFWatermarker::_updatePDF()()
```

Loop through the pages while applying the watermark



* Visibility: **private**



### \PDFWatermarker::_getTotalPages()

```
mixed PDFWatermarker::\PDFWatermarker::_getTotalPages()()
```





* Visibility: **private**



### \PDFWatermarker::_importPage()

```
void PDFWatermarker::\PDFWatermarker::_importPage()(integer $page_number)
```

Import page



* Visibility: **private**

#### Arguments

* $page_number **integer** - &lt;ul&gt;
&lt;li&gt;page number&lt;/li&gt;
&lt;/ul&gt;



### \PDFWatermarker::_watermarkPage()

```
void PDFWatermarker::\PDFWatermarker::_watermarkPage()(integer $page_number, boolean $watermark_visible)
```

Apply the watermark to a specific page



* Visibility: **private**

#### Arguments

* $page_number **integer** - &lt;ul&gt;
&lt;li&gt;page number&lt;/li&gt;
&lt;/ul&gt;
* $watermark_visible **boolean** - &lt;ul&gt;
&lt;li&gt;(optional) Make the watermark visible. True by default.&lt;/li&gt;
&lt;/ul&gt;



### \PDFWatermarker::_calculateWatermarkCoordinates()

```
array PDFWatermarker::\PDFWatermarker::_calculateWatermarkCoordinates()(integer $wWidth, integer $wHeight, integer $tWidth, $tHeight)
```

Calculate the coordinates of the watermark's position



* Visibility: **private**

#### Arguments

* $wWidth **integer** - &lt;ul&gt;
&lt;li&gt;watermark&#039;s width&lt;/li&gt;
&lt;/ul&gt;
* $wHeight **integer** - &lt;ul&gt;
&lt;li&gt;watermark&#039;s height&lt;/li&gt;
&lt;/ul&gt;
* $tWidth **integer** - &lt;ul&gt;
&lt;li&gt;page width&lt;/li&gt;
&lt;/ul&gt;
* $tHeight **mixed**



### \PDFWatermarker::setPageRange()

```
void PDFWatermarker::\PDFWatermarker::setPageRange()(integer $startPage, integer $endPage)
```

Set page range



* Visibility: **public**

#### Arguments

* $startPage **integer** - &lt;ul&gt;
&lt;li&gt;the first page to be watermarked&lt;/li&gt;
&lt;/ul&gt;
* $endPage **integer** - &lt;ul&gt;
&lt;li&gt;(optional) the last page to be watermarked&lt;/li&gt;
&lt;/ul&gt;



### \PDFWatermarker::savePdf()

```
void PDFWatermarker::\PDFWatermarker::savePdf()()
```

Save the PDF to the specified location



* Visibility: **public**


