## Nested Routes

define child routes like so

```javascript
const appRoutes = [
    { path: '/users', component: UsersComponent, children: [
        {path: ':id', component: UserComponent } // path will be /users/2
        {path: 'edit', component: UserEditComponent } // path will be /users/2/edit
    ]
    }
]
```

then on the parent component html add `<router-outlet></router-outlet>` directive to display the child route