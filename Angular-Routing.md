## Setup Routing

**app.module.ts**

import `import { Routes, RouterModule } from '@angular/router'; `

then define the routes for the app

```
const appRoutes: Routes = [
  {
    path: '', component: HomeComponent // The component to be loaded for the specified path
  },
  {
    path: 'users', component: UsersComponent
  }
  ...
]
```

then on the **@NgModule** decorator under **imports** add `RouterModule.forRoot(appRoutes)` where the **appRoutes** inside the argument is the routes defined above.