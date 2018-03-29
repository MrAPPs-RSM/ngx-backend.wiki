## Setup

Your API must have a route defined in your **enviroment.ts** which returns a JSON with the following structure:

* [setup.json](https://github.com/MrAPPs-RSM/ngx-backend/wiki/setup.json-example)

## Enviroment 

In the folder *src/enviroments* put the following files into it:

* [enviroment.ts](https://github.com/MrAPPs-RSM/ngx-backend/wiki/enviroment.ts-example)
* enviroment.prod.ts (only for production)
* [colors.scss](https://github.com/MrAPPs-RSM/ngx-backend/wiki/colors.scss-example)

## Assets & Logo 

You can also add a logo to your backend, just add an image called **logo.png** inside *src/assets/images* (recommended size: 240x50). If you add a logo, you need to add an **logo** property in your [enviroment.ts](https://github.com/MrAPPs-RSM/ngx-backend/wiki/enviroment.ts-example).assets. Like this:

```json```
{
"assets": {
        "logo": "/assets/images/logo.png",
        "imageError": "/assets/images/image-error.png"
    }
}
```

