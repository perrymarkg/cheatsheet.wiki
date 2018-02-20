## Setup Routing

**app.module.ts**

import `import { Routes, RouterModule } from '@angular/router'; `

then define the routes for the app

```
const appRoutes: Routes = [
  {
    path: '/path', component: HomeComponent // The component to be loaded for the specified path
  }
]
```

then on the **@NgModule** decorator under **imports** add `RouterModule.forRoot(appRoutes)` where the **appRoutes** inside the argument is the routes defined above.

**Sample app.module.ts Snippet**

```
...
import { Routes, RouterModule } from '@angular/router';
...
...
const appRoutes: Routes = [
  {
    path: '', component: HomeComponent
  },
  {
    path: 'users', component: UsersComponent
  }
  ...
]
...
@NgModule({
    declarations: [
    ...
    ],
    imports: [
    ...
    RouterModule.forRoot(appRoutes)
    ],
    providers: [...],
    bootstrap: [AppComponent]
})

export class AppModule { }
```

