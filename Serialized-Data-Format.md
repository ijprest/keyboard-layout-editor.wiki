The serialized data format used by the editor is a "simplified" JSON derivitive:
* The format is standard JSON, but to reduce the visual clutter and make it more readable, we relax the typical JSON rules by allowing key names to be specified without quotation marks.

The data itself is an array of _rows_ of keycaps:
* The first row starts with coordinate _y = 0_.
* Each subsequent row increments the _y_ coordinate by 1.
* Note that for readability the 'Raw Data' tab in the editor omits the leading and trailing square brackets.

Each row is an array of keycaps:
* Each row starts with coordinate _x = 0_.
* A JSON string specifies the label(s) on the next keycap.
* After each keycap, the current _x_ coordinate is incremented by the previous cap's width.
