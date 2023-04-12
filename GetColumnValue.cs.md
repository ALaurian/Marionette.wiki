##  `GetColumnValue (object sheet, int index)`

### Parameters
- `sheet` - A string representing the name of the worksheet to get the column value from.
- `index` - An integer representing the index of the column to get the value from.

### Returns
An `object` representing a list of values from the specified column.

### Remarks
This method uses the `Value2` property of the `Columns` object to retrieve the values from the specified column. The values are returned as a two-dimensional array of `object`s, which is then converted into a `List` of `object`s using LINQ.

---

##  `GetColumnValueModern (object sheet, int index)`

### Parameters
- `sheet` - A string representing the name of the worksheet to get the column value from.
- `index` - An integer representing the index of the column to get the value from.

### Returns
An `object` representing a list of values from the specified column.

### Remarks
This method is a modernized version of the `GetColumnValue` method. Instead of using LINQ to convert the two-dimensional array of `object`s to a `List` of `object`s, it uses a `for` loop to iterate over the values and add them to a `List` of `object`s. It also releases the COM object for the `Columns` object after it is done using it to free up memory.
