Calendar is a type of page which can contains events. It's useful to manage a schedule.

## Configuration 

| Name                 | Type    | Required | Description                                                          |
|----------------------|---------|----------|----------------------------------------------------------------------|
| putTranslationsFirst | boolean | no       | If true, the translatable displayed at the top of the form and not at the bottom |
| api                  | Object  | yes      | Api configuration                                                    |
| api.endpoint         | string  | yes      | Endopoint for CRUD operations on event entity                        |
| api.listEndpoint     | string  | yes      | Endopoint event list retrive. Events are filtered by a "start" parameter and "end" parameter defining the date range displayed. Those dates are in ISO 8601 format |
| submit               | Object  | no       | Submit configuration                                                 |
| submit.label         | string  | no       | Submit button label. Default: 'Save'                                 |
| fields               | Array   | yes      | Please see forms [fields](https://github.com/MrAPPs-RSM/ngx-backend/wiki/forms#fields)|


## API

The calendar will make the following HTTP requests

- **GET** */endpoint/:id* (retrieves the event data with :id)
- **PATCH** */endpoint/:id* (updates the event data with :id)
- **DELETE** */endpoint/:id* (deletes the event data with :id)
- **PUT** */endpoint/:scheduleId* (creates a new event in the :scheduleId calendar)


- **GET** */listEndpoint/:scheduleId*/ (retrieves events in the :scheduleId calendar)