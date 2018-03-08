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
        passwordResetEndpoint: 'test'
    }
};
```