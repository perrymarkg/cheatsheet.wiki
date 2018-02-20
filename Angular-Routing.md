## Setup Routing

**app.module.ts**

import `import { Routes, RouterModule } from '@angular/router'; `

then define the routes for the app

```javascript
const appRoutes: Routes = [
  {
    path: '/path', component: HomeComponent, // The component to be loaded for the specified path
    path: '/path/:id', component: UserComponent
  }
]
```

`path: '/path/:id'` allows to map the path to a dynamic path, useful for passing id or other variable in the route i.e `/path/1`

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