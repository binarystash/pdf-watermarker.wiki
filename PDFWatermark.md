===============

### Properties
----------



### Methods
----------

#### __construct

<code>
[void](http://php.net/manual/en/class.void.php) __construct($file)
</code>

Creates an instance of the watermark

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$file</td><td>string</td><td>path to the image file</td></tr></table>

#### setPosition

<code>
[void](http://php.net/manual/en/class.void.php) setPosition($position)
</code>

Set the watermark's position

##### Arguments

<table>
  <tr>
    <th>Name</th><th>Type</th><th>Description</th>
  </tr><tr><td>$position</td><td>string</td><td>'center','topright', 'topleft', 'bottomright', 'bottomleft'</td></tr></table>

#### setAsBackground

<code>
[void](http://php.net/manual/en/class.void.php) setAsBackground()
</code>

Apply the watermark below the PDF's content

#### setAsOverlay

<code>
[void](http://php.net/manual/en/class.void.php) setAsOverlay()
</code>

Apply the watermark over the PDF's content

#### usedAsBackground

<code>
[boolean](http://php.net/manual/en/class.boolean.php) usedAsBackground()
</code>

Checks if the watermark is used as a background

#### getPosition

<code>
string getPosition()
</code>

Returns the watermark's position

#### getFilePath

<code>
string getFilePath()
</code>

Returns the watermark's file path

#### getHeight

<code>
[integer](http://php.net/manual/en/class.integer.php) getHeight()
</code>

Returns the watermark's height

#### getWidth

<code>
[integer](http://php.net/manual/en/class.integer.php) getWidth()
</code>

Returns the watermark's width

