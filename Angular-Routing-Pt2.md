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

## Guarding Routes

create `authguard.service.ts`

```javascript
import {
  CanActivate,
  ActivatedRouteSnapshot,
  RouterStateSnapshot,
  Router
} from '@angular/router';
import { Observable } from 'rxjs/Observable';
import { Injectable } from '@angular/core';

import { AuthService } from './auth.service';

@Injectable()
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot,
              state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
    return this.authService.isAuthenticated()
      .then(
        (authenticated: boolean) => {
          if (authenticated) {
            return true;
          } else {
            return false;
          }
        }
      );
  }
}
```

create `auth.service.ts` for handling login process

```javascript
export class AuthService {
  isAuthenticated() {
    const promise = new Promise(
      (resolve, reject) => {
        // do login process here
        resolve(true);
      }
    );
    return promise;
  }
}
```

finally on the route definitions add `canActivate` which takes an array of Guards that you can use for the path. This guard will automatically protect child routes as well.

```javascript
const appRoutes = [
    ...
    {path: 'dashboard', canActivate: [AuthGuard], component: Dashboard}
]
```

**
```
Important: Do not forget to import the AuthGuard file and add 'AuthGuard' in the imports[] array 
```
**

## Guarding Child Routes

create `authguard.service.ts` file

```javascript
import {
  CanActivate,
  ActivatedRouteSnapshot,
  RouterStateSnapshot,
  Router,
  CanActivateChild
} from '@angular/router';
import { Observable } from 'rxjs/Observable';
import { Injectable } from '@angular/core';

import { AuthService } from './auth.service';

@Injectable()
export class AuthGuard implements CanActivate, CanActivateChild {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(route: ActivatedRouteSnapshot,
              state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
    return this.authService.isAuthenticated()
      .then(
        (authenticated: boolean) => {
          if (authenticated) {
            return true;
          } else {
            return false;
          }
        }
      );
  }
  // For protecting child routes
  canActivateChild(route: ActivatedRouteSnapshot,
                   state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
    return this.canActivate(route, state);
  }
}
```

create `auth.service.ts` for handling login process

```javascript
export class AuthService {
  isAuthenticated() {
    const promise = new Promise(
      (resolve, reject) => {
        // do login process here
        resolve(true);
      }
    );
    return promise;
  }
}
```

finally on the route definitions under the parent route of routes child routes you want to guard add `canActivateChild` which takes an array of Guards that you can use for guarding the child path.

```javascript
const appRoutes = [
    ...
    {path: 'profile', canActivateChild: [AuthGuard] component: ProfileComponent, children: [
        {path: 'edit', component: EditProfileComponent},
        {path: 'orders', component: OrdersComponent }
    ]
    }
]
```

**Important: Do not forget to import the AuthGuard file**

## Outsourcing Routes

create `app-route.module.ts`
```javascript
import { NgModule } from '@angular/core';
import { Routes, RouterModule } from '@angular/router';

import { HomeComponent } from './home/home.component';

const appRoutes: Routes = [
  { path: '', component: HomeComponent },
  ...
];

@NgModule({
  imports: [
    // RouterModule.forRoot(appRoutes, {useHash: true})
    RouterModule.forRoot(appRoutes)
  ],
  exports: [RouterModule]
})
export class AppRouteModule {

}
```

then on `app.module.ts`, import the created `app-route.module.ts` and add it under the imports of the `@ngModule` decorator

**app.module.ts snippet**
```javascript
import { AppRouteModule } from './app-route.module';
...
@NgModule({
  declarations: [
    ...
  ],
  imports: [
    ...
    AppRouteModule // The outsourced routes
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

## Passing Static Data to a route

on the route definitions add `data` attribute which accepts an array of key value pairs that will be passed to the component as static data

```javascript
const appRoutes = [
    {path: 'error-page', component: ErrorPageComponent, data: {message: 'Default error message', action: 'default action'}}
]
```

to retrieve the static data from the component

```javascript
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Data } from '@angular/router';

@Component({
  selector: 'app-error-page',
  template: `
    Message: {{message}}
    Action: {{action}}
  `,
})
export class ErrorPageComponent implements OnInit {
  message: string;
  action: string
  constructor(private route: ActivatedRoute) { }
  ngOnInit() {
    // this.errorMessage = this.route.snapshot.data['message'];
    this.route.data.subscribe(
      (data: Data) => {
        this.message = data['message'];
        this.action = data['action']
      }
    );
  }
}
```