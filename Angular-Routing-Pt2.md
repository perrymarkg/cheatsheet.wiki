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

## Wildcard Routes | Page Not found

```javascript
const appRoutes = [
    ...
    // Ensure that this is the last route defined to work properly
    {path: 'page-not-found', component: PageNotFoundComponent }
    {path: '**', redirectTo: '/page-not-found'}
]
```