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
| actions        | Object  | no       | Please see [actions](#actions)                                                    |
| selectMode     | string  | no       | 'multi' or 'single'. Default 'single'                                             |
| pager          | Object  | no       | Pagination configuration                                                          |
| pager.perPage  | number  | no       | Items per page. Default: 10                                                       |

## Columns

## Actions

Some examples can be found in [setup.json](https://github.com/MrAPPs-RSM/ngx-backend/wiki/setup.json-example)