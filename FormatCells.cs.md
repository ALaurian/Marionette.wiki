## `FormatCells(object sheet, string range, string fontName = "Calibri", int fontSize = 11,
        bool isBold = false,
        bool isItalic = false, bool isUnderline = false, bool isDoubleUnderline = false,
        XlHAlign horizontalAlignment = XlHAlign.xlHAlignLeft,
        XlVAlign verticalAlignment = XlVAlign.xlVAlignTop, bool wrapText = false,
        bool hasBorders = true, Color? borderColor = null,
        XlLineStyle borderLineStyle = XlLineStyle.xlLineStyleNone, XlBorderWeight borderWidth = XlBorderWeight.xlThin,
        Color? cellColor = null)`

This method formats the cells in a Microsoft Excel worksheet. It allows users to format the font, alignment, border, and cell background color.

### Parameters

* `sheet` - A `object` that represents the worksheet to format.
* `range` - A `string` that represents the range of cells to format.
* `fontName` - A `string` that represents the name of the font to use. Default value is "Calibri".
* `fontSize` - An `int` that represents the size of the font to use. Default value is 11.
* `isBold` - A `bool` that indicates whether the font is bold or not. Default value is `false`.
* `isItalic` - A `bool` that indicates whether the font is italic or not. Default value is `false`.
* `isUnderline` - A `bool` that indicates whether the font is underlined or not. Default value is `false`.
* `isDoubleUnderline` - A `bool` that indicates whether the font is double underlined or not. Default value is `false`.
* `horizontalAlignment` - A `XlHAlign` value that represents the horizontal alignment of the cell contents. Default value is `XlHAlign.xlHAlignLeft`.
* `verticalAlignment` - A `XlVAlign` value that represents the vertical alignment of the cell contents. Default value is `XlVAlign.xlVAlignTop`.
* `wrapText` - A `bool` that indicates whether the text in the cell should wrap. Default value is `false`.
* `hasBorders` - A `bool` that indicates whether the cell should have borders. Default value is `true`.
* `borderColor` - A nullable `Color` that represents the color of the borders. If set to null, the default color is used. Default value is `null`.
* `borderLineStyle` - A `XlLineStyle` value that represents the style of the borders. Default value is `XlLineStyle.xlLineStyleNone`.
* `borderWidth` - A `XlBorderWeight` value that represents the width of the borders. Default value is `XlBorderWeight.xlThin`.
* `cellColor` - A nullable `Color` that represents the background color of the cell. If set to null, the default color is used. Default value is `null`.

### Returns

This method does not return any value.

### Remarks

This method requires Microsoft Excel to be installed on the machine running the code. If the specified worksheet or range does not exist, an exception will be thrown. 

After calling this method, it is important to release the COM objects by calling `Marshal.ReleaseComObject()` on `cellRange` and `worksheet`.
