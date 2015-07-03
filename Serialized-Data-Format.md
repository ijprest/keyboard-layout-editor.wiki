This page describes the serialized data format used by keyboard-layout-editor.com.

The data is a JSON array of keyboard "rows".  


The data itself is an *array* of JSON objects:
* Note that for readability the 'Raw Data' tab in the editor omits the leading and trailing square brackets.


Subsequent objects in the array are *rows* of keycaps:
* Each row is, itself, a JSON array, so it must be enclosed in square brackets.
* The first row starts with coordinate _y = 0_ by default; each subsequent row increments the _y_ coordinate by 1.0.
* Each row resets the coordinate _x = 0_.
* A JSON _string_ in the row specifies the label(s) on the next keycap.
* After each keycap, the current _x_ coordinate is incremented by the previous cap's width.
* If a JSON _object_ is encountered, it specifies a set of properties for the next cap.

The available properties are:
* x, y - These specify _x_ and _y_ values to be _added_ to the current coordinates.  For example, specifying _x = 1_ will leave a 1.0x gap between the previous key and the next one.
* w, h - These specify the _width_ and _height_ of the next key.
* x2, y2, w2, h2 - These specify the _offset_ and _size_ of the second rectangle that is used to define oddly-shaped keys.
* c - Specifies the color of the keycap, in "#rrggbb" format, e.g., "#ff0000" indicates red.
  * This property is also applied to all subsequent keycaps.
* t - Specifies the color of the text on the keycap, in "#rrggbb" format.
  * This property is also applied to all subsequent keycaps.
* g - Specifies that the next key is 'ghosted'
  * This property is also applied to all subsequent keycaps.
* a - Specifies the text alignment.  This is a bit field of one or more of the following:
  * 1 - Center labels in the X direction
  * 2 - Center labels in the Y direction
  * 4 - Center the side-printed text
  * This property is also applied to all subsequent keycaps.
* f - Specifies the font height, on a scale of 1-5 (default 3)
  * This property is also applied to all subsequent keycaps.
* p - _Profile_ & row of the keycap
  * This property is also applied to all subsequent keycaps.
  * Supported profiles: DCS, DSA, SA
  * Supported profile "modifiers": SPACE, R1, R2, R3, R4, R5

Proposed properties:
* s - _Style_ of the keycap; this is a reference to a prototype keycap
* n - Specifies that the next key has a _nub_, _nipple_, or is a _deep dish_ key.

Keyboard Metadata:
------------------
Optionally, the first entry in the top-level JSON array can be a JSON object describing the keyboard metadata.  Supported metadata properties are: 
* "backcolor" (string) --- the background color for the keyboard editor area (default "#eeeeee")

Note:
-----
While the data format is standard JSON, to reduce the visual clutter and make it more readable and easier to edit, the "raw data" tab in the editor relaxes the normal rules by allowing key names to be specified without quotation marks.  It also removes the opening and closing square brackets around the entire array.

If you 'upload' or 'download' the layout as a JSON file, it will adhere to the strict JSON grammar.
