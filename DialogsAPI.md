### Information(`string title`, `string message`)
##### Return: `nil`
Creates a dialog with the given message and title.

### Error(`string message`)
##### Return: `nil`
Creates a dialog with the given message and *Warning!* as title. It has an orange *Ok* button.

### Error(`string message`)
##### Return: `nil`
Creates a dialog with the given message and *Error!* as title. It has a red *Ok* button.

### SelectElementInList(`string title`, `string list stringList`)
##### Return: `nil` or `string`
Creates a dialog with the given title and generates a list of the given string in `stringList`. If a user press *Cancel* button, it returns `nil`. Otherwise, it returns the selected string.

### SelectEnumItem(`string title`, `EnumType enumType`)
##### Return: `nil` or `EnumItem`
Creates a dialog with the given title and generates a list of `EnumItem` from the given `EnumType`. If a user press *Cancel* button, it returns `nil`. Otherwise, it returns the selected `EnumItem`.

### SelectFont(`string title`)
##### Return: `nil` or `EnumItem`
Creates a dialog with the given title and generates a list of `Font` given by `Enum.Font:GetEnumItems()`. Every text button has the corresponding font. If a user press *Cancel* button, it returns `nil`. Otherwise, it returns the selected `Font`.
