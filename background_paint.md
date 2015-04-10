#litehtml::background_paint

**litehtml::background_paint** class is used in ```document_container::draw_background``` function.

##Data members

###image
```C++
tstring image;
```
The ```image``` contains the background image URL. URL can be relative. Use the ```baseurl``` member to find the base URL for image.

###baseurl
```C++
tstring baseurl;
```
The base URL for image. Use the document base URL if this baseurl is empty.

###attachment
```C++
background_attachment attachment;
```
This is the [background-attachment](http://www.w3schools.com/cssref/pr_background-attachment.asp) CSS property. Can be one of the following values: 
   * **background_attachment_scroll** - CSS ```scroll```
   * **background_attachment_fixed** -  - CSS ```fixed```

###repeat
```C++
background_repeat repeat;
```
This the [background-repeat](http://www.w3schools.com/cssref/pr_background-repeat.asp) CSS property. Can be one of the following values: 
   * **background_repeat_repeat** - CSS ```repeat``` 
   * **background_repeat_repeat_x** - CSS ```repeat-x``` 
   * **background_repeat_repeat_y** - CSS ```repeat-y``` 
   * **background_repeat_no_repeat** - CSS ```no-repeat``` 

###color
```C++
web_color color;
```
This member defines the [background-color](http://www.w3schools.com/cssref/pr_background-color.asp) CSS property.

###clip_box
```C++
position clip_box;
```
Defines the position of the clipping box. See the [background-clip](http://www.w3schools.com/cssref/css3_pr_background-clip.asp) CSS property.

###origin_box
```C++
position origin_box;
```
Defines the position of the origin box. See the [background-origin](http://www.w3schools.com/cssref/css3_pr_background-origin.asp) CSS property.

###border_box
```C++
position border_box;
```
Defines the position of the border box.

###border_radius
```C++
css_border_radius border_radius;
```
Defines the border radius. See the [border-radius](http://www.w3schools.com/cssref/css3_pr_border-radius.asp) CSS property. The ```css_border_radius``` contains the vertical and horizontal  ```css_length``` values for every corner. Use the ```css_length::calc_percent``` function to support the percent units. Other units are converted into pixels.

###image_size
```C++
size image_size;
```
The size of the image. See the [background-size](http://www.w3schools.com/cssref/css3_pr_background-size.asp) CSS property.

###position_x and position_y
```C++
int position_x;
int position_y;
```
The horizontal and vertical position of the background image. See the [background-position](http://www.w3schools.com/cssref/pr_background-position.asp) CSS property. Note the position is calculated already.

###is_root
```C++
bool is_root;
```
is_root is ```true``` for the *root* item (```<body>```) so you have to apply the background to entire client area/window.
