```typescript
export const environment = {
    production: false,
    name: 'Ngx Backend',
    logo: true,
    api: {
        baseFilesUrl: 'http://0.0.0.0:5555/files/output/',
        baseUrl: 'http://0.0.0.0:5555/api/',
        setupEndpoint: 'setup'
    },
    auth: {
        tokenKey: 'access_token',
        login: {
            endpoint: 'persons/login?include=user',
            form: {
                title: 'Ngx Backend - Login',
                fields: {
                    base: [
                        {
                            key: 'username',
                            type: 'text',
                            label: 'Username',
                            placeholder: 'Username',
                            validators: {
                                required: true
                            }
                        },
                        {
                            key: 'password',
                            type: 'password',
                            label: 'Password',
                            placeholder: 'Password',
                            validators: {
                                required: true,
                                minLength: 4
                            }
                        }
                    ],
                },
                submit: {
                    label: 'Login'
                },
                buttons: [
                    {
                        class: 'btn-sm btn-link no-padding',
                        content: 'Forgot password?',
                        path: '/password-reset'
                    }
                ],
                isLoginForm: true
            }
        },
        passwordReset: {
            endpoint: 'api-endpoint',
            form: {
                class: 'col-sm-12 primary',
                title: 'Password reset',
                fields: {
                    base: [
                        {
                            key: 'email',
                            type: 'text',
                            label: 'Email',
                            placeholder: 'Email',
                            validators: {
                                required: true
                            }
                        }
                    ],
                },
                submit: {
                    label: 'Resetta password'
                },
                buttons: [
                    {
                        class: 'btn-sm btn-link no-padding',
                        content: 'Torna al login',
                        config: {
                            path: '/login'
                        }
                    }
                ]
            }
        },
        passwordChange: {
            endpoint: 'api-change-password-endpoint',
            form: {
                class: 'col-sm-12 primary',
                title: 'Change password',
                fields: {
                    base: [
                        {
                            key: 'newPassword',
                            type: 'password',
                            label: 'New password',
                            placeholder: 'New password',
                            validators: {
                                required: true
                            }
                        }
                    ]
                },
                submit: {
                    label: 'Update'
                }
            }
        }
    }
};
```

**NB:** NgxBackend default route for change password is ```/password-change?ACCESS_TOKEN_KEY={token}```. This route is enabled only if ```passwordChange``` on environment is setted.
Passing query string param ```ACCESS_TOKEN_KEY``` name is get by env on ```auth.tokenKey```.