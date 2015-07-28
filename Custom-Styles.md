Using Custom Styles
===================
You can now use custom styles to modify the appearance of keycaps in your keyboard layouts.  Custom styles are just a [CSS stylesheet](https://en.wikipedia.org/wiki/Cascading_Style_Sheets) that is applied to your layout.

Fonts
-----
To use a custom font in your layout, add a `@font-face` tag that points to the font files.  E.g., to use the Fredoka One font from [Google Fonts](https://www.google.com/fonts), you would first reference the font in your Custom Styles:

````css
@font-face {
  font-family: 'Fredoka One';
  font-style: normal;
  font-weight: 400;
  src: local('Fredoka One'), local('FredokaOne-Regular'), url(http://fonts.gstatic.com/s/fredokaone/v4/SL0aFUFfkFMMdariYQ3_YY4P5ICox8Kq3LLUNMylGO4.woff2) format('woff2');
  unicode-range: U+0000-00FF, U+0131, U+0152-0153, U+02C6, U+02DA, U+02DC, U+2000-206F, U+2074, U+20AC, U+2212, U+2215, U+E0FF, U+EFFD, U+F000;
}
````

Once the font is referenced, you could change all your keycaps to make use of it:
````css
* { font-family: 'Fredoka One'; }
````

Style Limitations
-----------------