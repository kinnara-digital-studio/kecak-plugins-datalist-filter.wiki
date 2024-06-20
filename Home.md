# Datalist Filter

This plugin contains:
* [[Activity Date Time Filter|Home#Activity Date Time Filter]]
* [[Date Time Filter|Home#Date Time Filter]]
* [[Exact Filter|Home#Exact Filter]]
* [[Multi-value Text Filter|Home#Multi-value Text Filter]]
* [[Operator Filter|Home#Operator Filter]]
* [[Process Assignment|Home#Process Assignment]]
* [[Process Definition|Home#Process Definition]]
* [[Value (Label)|Home#Value (Label)]]
* [[Negation (Beta)|Home#Negation(Beta)]]
* [[Option Label|Home#Option Label]]
* [[Select Box|Home#Select Box]]
* [[Multiple Value (WIP)|Home#Multiple Value (WIP)]]

## Activity Date Time Filter

### Plugin Type

Datalist Filter

### Overview

Filter the datalist using the activity date time.

![Screenshot from 2024-06-19 09-57-08](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/75937387-1b04-46ad-9df5-de4d4e74ff0d)

### Plugin Properties

* _Show Time_ - To show the time in the filter
* _Single Value_ - Show filter as single value instead of range
* _Default Value_ - Give a default value to the filter
* _Activities_ - 
* _Date Field_ - Most usable when single value is selected, specifying the parameter is the start date or finish date.

![Screenshot from 2024-06-19 09-57-48](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/d443b78f-338f-4a3b-b709-afc4d2c72eb3)

## Date Time Filter

### Plugin Type

Datalist Filter

### Overview
Filter the datalist using date time.

![Screenshot from 2024-06-19 13-06-33](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/10643216-5af0-45c8-9925-86125aee9887)

### Plugin Properties
* _Show Time_ - To show the time in the filter.
* _Single Value_ - Show filter as single value instead of range.
* _Format_ - Give a date format.
* _Database Date Function_ - Convert database date time to date time format.
* _Filter Value Date Function_ - Convert filter value to date time format.
* _Dafault Value_ - Give a default value.

![Screenshot from 2024-06-19 13-12-06](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/c31943dc-743d-488a-8fdd-71a88a389101)

## Exact Filter

### Plugin Type

Datalist Filter

### Overview
Give an exact value in the filter.

![Screenshot from 2024-06-19 13-55-23](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/f67c006d-cce0-457f-84a7-206888cdce98)

### Plugin Properties
* _Default Value_ - Give a default value to the filter.

![Screenshot from 2024-06-19 13-56-16](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/da6c9a14-966c-4488-9485-30406eebeca9)

## Multi-value Text Filter

### Plugin Type

Datalist Filter

### Overview
Filter data from multiple columns.

![Screenshot from 2024-06-19 14-08-14](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/a502d49e-793d-4b9b-9306-33662fc2f9cc)

### Plugin Properties
* _Columns_ - Set which columns that you want to filter
* _Searching Message_ - Set custom messages when the data is being searched
* _Loading More Message_ - Set custom message when loading the data
* _No Results Message_ - Set custom message when the filtered data is empty
* _Error Loading Message_ - Set custom message when error loading the data

![Screenshot from 2024-06-19 14-10-39](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/2b0f8eb2-b0fa-4c3a-a27a-8aa9ae2fd9ae)

## Operator Filter

### Plugin Type

Datalist Filter

### Overview
Filter data using comparison operators.

![Screenshot from 2024-06-20 09-48-38](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/3ff542a6-e96f-4d29-8b5c-d2910bd9413a)

### Plugin Properties
* _Default Value_ - Give a default value.
* _Operator Type_ - Set the operator type.
* _Default Operator_ - Set the default operator.

![Screenshot from 2024-06-20 09-49-27](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/39df3614-84b7-4b09-bf9d-829d0d26d45a)

## Process Assignment

### Plugin Type

Datalist Filter

### Overview
Filter data by using activity id from process name.

![Screenshot from 2024-06-20 10-01-15](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/e0658bc2-9aa1-44f7-baea-40ac6270ef97)

### Plugin Properties
* _Process_ - Select the process name.

![Screenshot from 2024-06-20 10-05-27](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/f359da37-8d49-404b-876a-6eecc44c3f23)

## Options Label

### Plugin Type

Datalist Filter

### Overview
Filter data by using options binder

![Screenshot from 2024-06-20 10-24-20](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/47f32bd2-acf4-47ef-83f7-8248043fe3ce)

### Plugin Properties
* _Default Value_ - Set the default value.
* _Options Binder_ - Select the options binder.
* _Filter On_ - Select what data that want to be filter on.

![Screenshot from 2024-06-20 10-38-30](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/8c35595c-d118-4f39-b8fd-90c7d4af77db)

## Select Box

### Plugin Type

Datalist Filter

### Overview
Filter data by giving the custom label and using select box

![Screenshot from 2024-06-20 14-48-18](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/3c09f9fb-618e-4943-8486-2cdd1d967eb4)

### Plugin Properties
* _Default Value_ - Set the default value.
* _Table_
     * _Value_ - Give the exact value if the filter.
     * _Label_ - Give the custom label to the value.
* _Or Choose Options Binder_ - Select the options binder.
* _Size (px)_ - Customize the size of the select box.
* _Multivalue_ - Check if the selection can be multivalue.

![Screenshot from 2024-06-20 14-51-49](https://github.com/kinnara-digital-studio/kecak-plugins-datalist-filter/assets/163494849/3a877fcc-0596-4f7f-a348-6ac8ff620800)

# Version History

* Initial creation