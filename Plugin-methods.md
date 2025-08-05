# Plugin methods

For the most up-to-date and detailed information, please refer to the [docs](https://github.com/SimonLitt/jquery-consistent-listbox/tree/main/docs) directory.

## add
**add(item, [, is_quiet][, e])**

Adds a item.

Parameters:

**item**	_Type:object_	Item data.

**is_quiet**	_Type:boolean_	Disable or enable call `onChange`. Default false.

**e**	_Type:object_	jQuery event or another data which will be transferred to `onChange`. Default null.
## clear
**clear([, is_quiet][, e])**

Deletes all items.

Parameters:

**is_quiet**	_Type:boolean_	Disable or enable call `onChange`. Default false.

**e**	_Type:object_	jQuery event or another data which will be transferred to `onChange`. Default null.
## delete
**delete(value[, is_quiet][, e])**

Deletes the specified item.

Parameters:

**value**	_Type:string_	Item value.

**is_quiet**	_Type:boolean_	Disable or enable call `onChange`. Default false.

**e**	_Type:object_	jQuery event or another data which will be transferred to `onChange`. Default null.

## getAllData
**getAllData([is_as_array][, is_return_text][, text_alias])**

Gets assigned data.

Parameters:

**is_as_array**	_Type:boolean_	Whether to return the result as an array (sorted as in the listbox control), otherwise return the object (when iterating over the properties of this object, the result will be sorted by value). Default false.

**is_return_text**	_Type:boolean_	Update data object field with the item text. Default false.

**text_alias**	_Type:string_	From which property of the data to take the value of the text. Default is empty string, which means take it from the `text` property of the data object.
## getData
**getData()**

Gets selected item assigned data.
## getDataVar
**getDataVar(key)**

Gets a user-defined data property by key.

Parameters:

**key** 	_Type:string_ 	Property key.
## getItem
**getItem(value[, is_with_data])**

Gets item object by an item value.

Parameters:

**value** 	_Type:string_ 			An item value.

**is_with_data** 	_Type:boolean_  	Whether to return assigned data. Default true.
## getItemData
**getItemData(value)**

Gets item assigned data by an item value.

Parameters:

**value**	_Type:string_	An item value.

## getItemDataVar

**getItemDataVar(value, key)**

Gets user-defined data property by item value and property key.

Parameters:

**value**	_Type:string_	An item value.

**key** 	_Type:string_ 	Property key.
## getItemText
**getItemText(value)**

Gets item text by value.

Parameters:

**value**	_Type:string_	- An item value.
## getSortOrder
**getSortOrder()**

Returns `sort_order` property of the related data. 
## getText
**getText()**

Gets selected item text.
## hasItem
**hasItem(value)**

Checks if an element with the specified value exists.

Parameters:

**value**	_Type:string_	An item value.
## hasSelected
**hasSelected()**

Checks if at least one item is selected.
## insert
**insert(index, item, [, is_quiet][, e])**

Inserts a item into the specified position.

Parameters:

**index**	_Type:number_	Insert position. `autoSort` option can change position after insetrtion.

**item**	_Type:object_	Item data.

**is_quiet**	_Type:boolean_	Disable or enable call `onChange`. Default false.

**e**	_Type:object_	jQuery event or another data which will be transferred to `onChange`. Default null.
## item
**item([is_with_data])**

Gets selected item object.

Parameters:

**is_with_data**	_Type:boolean_	Whether to return assigned data. Default true.
## items
**items([is_with_data])**

Gets list of selected items.

Parameters:

**is_with_data**	_Type:boolean_	Whether to return assigned data. Default true.
## length
**length()**

Returns the number of items.
## remove
remove([is_quiet][, e])

Removes the selected items.

Parameters:

**is_quiet**	_Type:boolean_	Disable or enable call `onChange`. Default false.

**e**	_Type:object_	jQuery event or another data which will be transferred to `onChange`. Default null.
## replace

**replace(new_data[, is_quiet][, e])**

Deletes all items and insert specified new items.

Parameters:

**new_data**	_Type:object_	Data object.

**is_quiet**	_Type:boolean_	Disable or enable call `onChange`. Default false.

**e**	_Type:object_	jQuery event or another data which will be transferred to `onChange`. Default null.

## replaceData
**replaceData(new_data[, is_update_text][, text_alias])**

Replaces the user-defined data with a new object.

Parameters:

**new_data** 	_Type:object_ 			Data object.

**is_update_text** 	_Type:string_  	Whether to update the item text. Default false.

**text_alias** 	_Type:string_ 	From which property of the data to take the value of the text. Default is empty string, which means take it from the `text` property of the data object.
## replaceItemData
replaceItemData(value, new_data[, is_update_text][, text_alias])

Replaces the user-defined data with a new object by item value.

Parameters:

**value**	_Type:string_	An item value.

**new_data** 	_Type:object_ 			Data object.

**is_update_text** 	_Type:string_  	Whether to update the item text. Default false.

**text_alias** 	_Type:string_ 	From which property of the data to take the value of the text. Default is empty string, which means take it from the `text` property of the data object.
## select
**select(value[, is_quiet][, e])**

Selects the specified item.

Parameters:

**value** 	string | Array.<string> 			An item value, or an array of item values. If the value is null or undefined, the selection is removed.

**is_quiet** 	_Type:boolean_ 	Disable or enable call `onChange`. Default false.

**e** 	_Type:object_	jQuery event or another data which will be transferred to `onChange`. Default null.

## setDataVar
**setDataVar(key, prop)**

Sets a user-defined data property by key. 

Parameters:

**key** 	_Type:string_ 	Property key.

**prop** 	_Type:string_ 	Property value.
## setItemDataVar
**setItemDataVar(value, key, prop)**

Sets user-defined data property by item value and property key.

Parameters:

**value**	_Type:string_	An item value.

**key** 	_Type:string_ 	Property key.

**prop** 	_Type:string_ 	Property value.

## setItemText
**setItemText(value, text)**

Sets item text by value.

Parameters:

**value**	_Type:string_	An item value.

**text** 	_Type:string_ 	New text for the selected item.
## setItemVal
**setItemVal(value, new_value[, is_quiet][, e])**

Replaces selected item value.

Parameters:

**value** 	_Type:string_ 	An item value.

**new_value** 	_Type:string_ 	New item value.

**is_quiet**	_Type:boolean_	Disable or enable call `onChange`. Default false.

**e**	_Type:object_	jQuery event or another data which will be transferred to `onChange`. Default null.
## setSortOrder
**setSortOrder(sort_order)**

Sets `sort_order` property of the related data.

Parameters:

**sort_order** 	_Type:number_ 	`sort_order` value.

## setText
**setText(text)**

Sets selected item text.

Parameters:

**text** 	_Type:string_ 	New text for the selected item.
## setVal
**setVal(new_value[, is_quiet][, e])**

Replaces selected item value.

Parameters:

**new_value** 	_Type:string_ 	New item value.

**is_quiet**	_Type:boolean_	Disable or enable call `onChange`. Default false.

**e**	_Type:object_	jQuery event or another data which will be transferred to `onChange`. Default null.
## sort
**sort()**

Sorts items. 
## sortBy
**sortBy([is_sort_by_data_prop])**

Sorts items. 

Parameters:

**is_sort_by_data_prop** 	_Type:boolean_ 	Determines whether sorting will be done by `sort_order` property of the related data. Default null, what does sort by item text mean. If true, then sort by `sort_order` property of the related data. If false, then sort by value.
## unsetDataVar
**unsetDataVar(key)**

Unsets a user-defined data property property by key.

Parameters:

**key** 	_Type:string_ 	Property key.
## unsetItemDataVar
**unsetItemDataVar(value, key)**

Unsets a user-defined data property property by item value and property key. 

Parameters:

**value**	_Type:string_	An item value.

**key** 	_Type:string_ 	Property key.
## updateData
**updateData(data[, is_update_text][, text_alias])**

Updates related user-defined data. All unaffected properties remain unchanged.

Parameters:

**data**	_Type:object_	Data object.

**is_update_text**	_Type:string_	Whether to update the item text. Default false.

**text_alias**	_Type:string_	From which property of the data to take the value of the text. Default is empty string, which means take it from the `text` property of the data object.

## updateItemData
**updateItemData(value, data[, is_update_text][, text_alias])**

Updates related user-defined data by item value. All unaffected properties remain unchanged.

Parameters:

**value**	_Type:string_	An item value.

**data**	_Type:object_	Data object.

**is_update_text**	_Type:string_	Whether to update the item text. Default false.

**text_alias**	_Type:string_	From which property of the data to take the value of the text. Default is empty string, which means take it from the `text` property of the data object.


## val
**val()**

Returns selected item value.
## vals
**vals()**

Returns selected items values.

# Additional
Standard jQuery Widget Factory methods are available, such as option.