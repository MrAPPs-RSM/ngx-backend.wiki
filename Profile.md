Profile page, is a simple page like all the other [pages](https://github.com/MrAPPs-RSM/ngx-backend/wiki/pages) defined in your [setup.json](https://github.com/MrAPPs-RSM/ngx-backend/wiki/setup.json-example). Here is an example of its configuration:

```json
{
   "pages": [
       {
         "path": "profile",
         "type": "profile",
         "params": {
           "menu": {
             "title": "Profile",
             "sidebar": false,
             "breadcrumbLevel": 1
           }
         }
       }
   ]
}
```

Inside this page, you can create forms, tables (**FUTURE SUPPORT**), and if your backend support multi-lang, you can change from here the language of it. For further information about languages, please read [here](https://github.com/MrAPPs-RSM/ngx-backend/wiki/languages)