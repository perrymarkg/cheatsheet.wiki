## Setup Routing

**app.module.ts**

import `import { Routes, RouterModule } from '@angular/router'; `

then define the routes for the app

```javascript
const appRoutes: Routes = [
  {
    path: '/path', component: HomeComponent, // The component to be loaded for the specified path
    path: '/user/:id/:name', component: UserComponent // maps the path to a dynamic path which can be retrieve via ActivatedRoute directive
  }
]
```

`path: '/user/:id/:name'` see **Retrieving Parameters** below

then on the **@NgModule** decorator under **imports** add `RouterModule.forRoot(appRoutes)` where the **appRoutes** inside the argument is the routes defined above.

**Sample app.module.ts Snippet**

```javascript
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

## Routing on html template

on the template file where the navigation will be, add it like so..

```html
<ul class="nav nav-tabs">
    <li role="presentation" routerLinkActive="active" 
[routerLinkActiveOptions]="{exact: true}"><a routerLink="/">Home</a></li>
    <li role="presentation" routerLinkActive="active"><a routerLink="/servers">Servers</a></li>
    <li role="presentation" routerLinkActive="active"><a [routerLink]="['/users']">Users</a></li>
</ul>
```

`routerLink="/servers"` this will tell where the route should go when clicked

`[routerLink]="['/users']"` is another alternative which accepts an array of arguments which will be later on rendered as a route path. i.e `[routerLink]="['/path1', 'path2', 'path3']"`

`routerLinkActive="active"` is the css class that is to be applied when the route matches the selected link

`[routerLinkActiveOptions]="{exact: true}"` directive that tells the `routerLinkActive` to only apply the css class if the route path is an exact match 

Finally, on the html template where you want the route contents/components to render add `<router-outlet></router-outlet>`

**html snippet**
```html
<div class="container">
    <div class="row">
        <div class="col-md-12">
            <ul class="nav nav-tabs">
                <li role="presentation" routerLinkActive="active"
                [routerLinkActiveOptions]="{exact: true}"><a routerLink="/">Home</a></li>
                <li role="presentation" routerLinkActive="active"><a routerLink="/servers">Servers</a></li>
                <li role="presentation" routerLinkActive="active"><a routerLink="/users">Users</a></li>
           </ul>
        </div>
    </div>
</div>
<div class="container">
    <div class="row">
        <router-outlet></router-outlet>
    </div>
</div>
```

## Navigating Programatically

```javascript
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';

@Component({
  selector: 'app-root',
  template: `
  <button (click)="onNavigate()">Navigate</button>
  `,
  styleUrls: ['./app.component.css']
})
export class TestComponent implements OnInit
{
  constructor(private router: Router){}
  ngOnInit(){}
  onNavigate(){
    this.router.navigate(['/path'])
  }
}
```

## Navigating Programatically using relative paths

```javascript
import { Component, OnInit } from '@angular/core';
import { Router, ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-root',
  template: `
  <button (click)="onNavigate()">Navigate</button>
  `,
  styleUrls: ['./app.component.css']
})
export class TestComponent implements OnInit
{
  constructor(private router: Router, private route: ActivatedRoute){}
  ngOnInit(){}
  onNavigate(){
    this.router.navigate(['/path'], {relativeTo: this.route})
  }
}
```

## Retrieving Parameters

with a path defined as `path: '/user/:id/:name'` you can retrieve `:id` and `:name` parameters like so.

```javascript
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Params } from '@angular/router';

@Component({
  selector: 'app-root',
  template: `ID: {{id}} Name: {{name}}`
})
export class TestComponent implements OnInit
{
  id;
  name;
  constructor( private route: ActivatedRoute){}
  ngOnInit(){
    // Retrieve parameters
    this.id = this.route.snapshot.params['id']
    this.name = this.route.snapshot.params['name']
    // Retrieve query params and fragment ?edit=true&page=1#loading
    this.route.snapshot.queryParams['edit'];
    this.route.snapshot.queryParams['page'];
    this.route.snapshot.fragment
    // Retrieve parameters reactively
    this.route.params.subscribe(
      (params: Params) => {
        this.id = params['id'];
        this.name = params['name'];
      }
    )
    // Retrieve query params and fragment reactiveliy
    this.route.queryParamMap.subscribe(
      (params: Params) => {
        params.edit;
        params.page;
      }
    )
    this.route.fragment.subscribe( (param) => {
      param
    })
  }
}
```

## Passing Parameters

```javascript
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';

@Component({
  selector: 'app-root',
  template: `
    <!-- /path?edit=true&page=1#loading -->
    <a [routerLink]="['/path']"
    [queryParams]="{edit: true, page: 1 }"
    fragment="loading"
    ></a>
    <button (click)="onNavigate()">Navigate</button>
  `
})
export class TestComponent implements OnInit
{
  constructor( private router: Router){}
  ngOnInit(){}
  onNavigate(){
    // /users?edit=true&page=1#loading
    this.router.navigate(
      ['/users'], 
      { 
        queryParams: {edit: 'true', page: '1'},
        fragment: 'loading'
      }
    )
  }
}
```