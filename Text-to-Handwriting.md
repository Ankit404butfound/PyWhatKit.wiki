```py
text_to_handwriting(string: str, save_to: str = "pywhatkit.png", rgb: tuple = (0, 0, 0)) -> None
```

This is used to convert a string to an Image with Handwritten Characters. <br>
Example: `pywhatkit.text_to_handwriting("Hello")`

By default the output filename is `pywhatkit.png` but you can change it by specifying a value for the parameter. <br>
Example: `pywhatkit.text_to_handwriting("Hello", "filename.png")`

The default color value for the handwritten text is Black `rgb(0, 0, 0)` which can be changed as per choice. <br>

> Note: There is no support for custom hand writings currently.

Example: `pywhatkit.text_to_handwriting("Hello", "filename.png", (0, 0, 138))`

<br>

![Example](https://raw.githubusercontent.com/Ankit404butfound/PyWhatKit/master/Images/text_to_handwriting.PNG)