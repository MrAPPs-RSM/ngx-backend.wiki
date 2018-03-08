In your [setup.json](https://github.com/MrAPPs-RSM/ngx-backend/wiki/setup.json-example), you have to define all the **pages** of your backend.

At the moment, the following types are supported:

* [Dashboard](https://github.com/MrAPPs-RSM/ngx-backend/wiki/dashboard)
* Group
* [Table](https://github.com/MrAPPs-RSM/ngx-backend/wiki/table)
* [Form](https://github.com/MrAPPs-RSM/ngx-backend/wiki/form)
* [Profile](https://github.com/MrAPPs-RSM/ngx-backend/wiki/profile) (required if you want to allow your users to manage [languages](https://github.com/MrAPPs-RSM/ngx-backend/wiki/languages))

## Configuration

| Name   | Type   | Required | Description                                                                                                               |
|--------|--------|----------|---------------------------------------------------------------------------------------------------------------------------|
| path   | string | yes      | The path that the component must match (example: users => www.backend.com/panel/users)                                    |
| type   | string | yes      | Defines which type of component the page must load. If you select a group, then you can define other components inside it |
| [params](#params) | Object | yes      | List of parameters that defines the page behaviour

### Params 

Test
        




