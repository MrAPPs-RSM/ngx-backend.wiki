Table is a type of page you can create to display a list of data from your database. It has all the features of [ng2-smart-table](https://github.com/akveo/ng2-smart-table) and more.

## Configuration

| Name           | Type    | Required | Description                                                                       |
|----------------|---------|----------|-----------------------------------------------------------------------------------|
| title          | string  | no       | Title displayed in the header of the table                                        |
| lang           | boolean | no       | If table has multi-lang content                                                   |
| api            | Object  | yes      | Api configuration                                                                 |
| api.endpoint   | string  | yes      | Endpoint to call to retrieve data                                                 |
| api.filter     | string  | no       | If enabled, table will call endpoint?filter=filter                                |
| drag           | Object  | no       | If enabled, table will support the drag&drop to sort feature                      |
| drag.sortField | string  | no       | Default: 'weight'                                                                 |
| drag.endpoint  | string  | no       | If not defined, it will be api.endpoint/sort                                      |
| drag.method    | string  | no       | Method to use to call drag.endpoint. Default: patch                               |
| noDataLabel    | string  | no       | Message to display when the api returns an empty result. Default: 'No data found' |
| columns        | Object  | yes      | Please see [columns](#columns)                                                    |
| generalActions | Array   | no       | Please see [actions](#actions)                                                    |
| actions        | Object  | no       | Table actions (edit, create, delete...)                                           |
| actions.columnTitle | Object  | no  | Actions column title. Default: 'Actions'                                          |
| actions.add    | Object  | no       | Please see [actions](#actions)                                                    |
| actions.list   | Object  | no       | Please see [actions](#actions)                                                    |
| selectMode     | string  | no       | 'multi' or 'single'. Default 'single'                                             |
| pager          | Object  | no       | Pagination configuration                                                          |
| pager.perPage  | number  | no       | Items per page. Default: 10                                                       |

## Columns

Columns defines the structure of the table. Each key of the columns object has the following configuration

| Name   | Type    | Required | Description                                                                                                 |
|--------|---------|----------|-------------------------------------------------------------------------------------------------------------|
| title  | string  | yes      | Title of the column                                                                                         |
| type   | string  | yes      | text | boolean | email | url | color | image                                                                |
| hidden | boolean | no       | If true, column will be not visible                                                                         |
| width  | string  | no       | Example: 10% (it may be used for numbers)                                                                   |
| sort   | boolean | no       | If false, table data will not be sortable by column                                                         |
| filter | Object  | no       | If not set, filter will be based on **type**.  You can create a select filter in [this way](#select-filter) |

### Select filter

Example of a select filter for column. Please note that **config.options** can be an array or a string which defines the endpoint to call to retrieve that array.

```json
"filter": {
  "type": "select",
  "config": {
    "placeholder": "Select...",
    "options": [
      {"id": 1, "text": "Value 1"},
      {"id": 2, "text": "Value 2"},
    ],
    "options": "endpoint/options"
  }
}
```

## Actions

Table actions can be **generalActions** which work on all the table data, and **actions** which work on a single row.
All the actions have the same structure. Please note that **generalActions** and **actions.list** are arrays of action Objects, instead, **actions.add** is a single action object. 

| Name      | Type   | Required | Description                                                                  |
|-----------|--------|----------|------------------------------------------------------------------------------|
| name      | string | yes      | Name of the action                                                           |
| content   | string | yes      | Content of the action button (can be also HTML)                              |
| class     | string | no       | Defines the color of the button: success | info | warning | danger | default |
| enableOn  | string | no       | Enable action only if the boolean field of the row is true                   |
| visibleOn | string | no       | Hide action only if the boolean field of the row is false                    |
| config    | Object | yes      | Please see [config](#config)                                                 |

 



Some examples can be found in [setup.json](https://github.com/MrAPPs-RSM/ngx-backend/wiki/setup.json-example)