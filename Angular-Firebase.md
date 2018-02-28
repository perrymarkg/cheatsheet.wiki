## Setup Firebase with simple login

Setup [Firebase](https://firebase.google.com) first and enable **Email/Password** sign-in method then add in user.

Install angular fire 2 on the project

```
npm install angularfire2 firebase --save
```

Create `/src/env/env.ts` file

```javascript
export const env = {
  production: false,
  firebase: {
    apiKey: '<your-key>',
    authDomain: '<your-project-authdomain>',
    databaseURL: '<your-database-URL>',
    projectId: '<your-project-id>',
    storageBucket: '<your-storage-bucket>',
    messagingSenderId: '<your-messaging-sender-id>'
  }
};
```

KEYS can be accessed from the firebase project console.

Modify `app.module.ts`

Import the following

```javascript
import { AngularFireModule } from 'angularfire2';
import { AngularFireDatabaseModule} from 'angularfire2/firestore';
import { AngularFireAuthModule } from 'angularfire2/auth';
import { env } from './env/env';
```

then add this to the `imports[]` array

```javascript
imports: [
    AngularFireModule.initializeApp(env.firebase),
    AngularFireAuthModule,
    AngularFireDatabaseModule
]
```

## Create Login Service

`services/login.service.ts`
```javascript
import { Injectable } from '@angular/core';
import { AngularFireAuth } from 'angularfire2/auth';
import { Router } from '@angular/router';
import * as firebase from 'firebase/app';

import { Observable } from 'rxjs/Observable';

@Injectable()
export class LoginService {

    auth: Observable<firebase.User>;
    user:boolean | firebase.User;

    constructor(private firebaseAuth: AngularFireAuth, private router: Router){
        this.auth = this.firebaseAuth.authState;
        this.auth.subscribe( r => {
            if(r){
                this.user = r;
                // this.router.navigate(['/dashboard']); // enable to redirect
            }            
        })
    }

    login(email: string, password: string):Promise<{valid:boolean, message:string}>{
        return this.firebaseAuth.auth
        .signInWithEmailAndPassword(email, password)
        .then( r => {
            return {valid: true, message:''}
        })
        .catch( r => {
            return {valid: false, message:r.message}
        })
    }

    logOut(){
        this.firebaseAuth.auth.signOut();
    }

}
```

Generate new login component `ng g c login`

**`login/login.component.ts`**

```javascript
import { Component, OnInit } from '@angular/core';
import { FormGroup, FormControl, Validators } from '@angular/forms';

import { LoginService } from '../services/login.service';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  styleUrls: ['./login.component.css']
})
export class LoginComponent implements OnInit {

  disableBtn: boolean = false;
  generalError: string | boolean = false;
  loginForm: FormGroup;
  constructor(private loginService: LoginService) { }

  ngOnInit() {
    this.loginService.auth.subscribe( r => {
      if( r ){
        console.log('logged in');
      }
      else {
        console.log('logged out');
      }
    })
    this.loginForm = new FormGroup({
      username: new FormControl('', Validators.required),
      password: new FormControl('', Validators.required)
    })
  }

  onSubmit(){
    
    if( !this.loginForm.controls['username'].valid ){
      this.loginForm.controls['username'].markAsTouched()
    }
    if( !this.loginForm.controls['password'].valid ){
      this.loginForm.controls['password'].markAsTouched()
    }
    
    if( this.loginForm.controls['username'].valid && this.loginForm.controls['password'].valid ){
      this.disableBtn = true;
      this.generalError = false;
      this.loginService
        .login(this.loginForm.controls['username'].value, this.loginForm.controls['password'].value)
        .then( r => {
          this.disableBtn = false;
          if( !r.valid )
            this.generalError = r.message
        }) 
    }
    
  }

  onLogout(){
    this.loginService.logOut();
  }

}
```

**`login/login.component.html`**

```html
<div class="wrapper">
  <form class="login-form" [formGroup]="loginForm" (ngSubmit)="onSubmit()">
    <h3 class="text-center">Login</h3>
    <div class="alert alert-danger" role="alert" [hidden]="!generalError">
      {{ generalError }}
    </div>
    <div class="form-group">
      <input type="text" class="form-control" placeholder="Username" formControlName="username" />
      <div class="error" 
        [hidden]="loginForm.controls['username'].valid || !loginForm.controls['username'].touched">Field is required</div>
    </div>
    <div class="form-group">
      <input type="password" class="form-control" placeholder="Password" formControlName="password" />
      <div class="error" [hidden]="loginForm.controls['password'].valid || !loginForm.controls['password'].touched">Field is required</div>
    </div>
    <div class="form-group text-right">
      <button class="btn btn-primary" [disabled]="disableBtn">Login</button>
      <a class="btn btn-primary" [hidden]="logout" (click)="onLogout()">Logout</a>
    </div>
  </form>
</div>
```

## Guard the route using the created login.service

create `services/authguard.service.ts`

```javascript
import {
    CanActivate,
    ActivatedRouteSnapshot,
    RouterStateSnapshot,
    Router
  } from '@angular/router';
import { Observable } from 'rxjs/Observable';
import { Injectable } from '@angular/core';
import { LoginService } from './login.service';
  
@Injectable()
export class AuthGuard implements CanActivate {
    
    private loggedIn = new Observable();
    constructor(private loginService: LoginService, private router: Router) {}

    canActivate(
        route: ActivatedRouteSnapshot,
        state: RouterStateSnapshot
    ): Observable<boolean> | Promise<boolean> | boolean {
        return new Observable( observer => {
            this.loginService.auth.subscribe( (result) => {
                if( result ){
                    observer.next(true);
                    observer.complete();                      
                }
                else {
                    observer.next(false);
                    observer.complete();
                    this.router.navigate(['/login']);
                }
            })
            
        })
    }
    
}
```

Finally piece it all together in the `app.module.ts` 

**Snippet**
```javascript
...
import { AuthGuard } from './services/authguard.service';
...

const appRoutes: Routes = [
  { path: '', component: FrontendComponent },
  { path: 'dashboard', canActivate: [AuthGuard], component: DashboardComponent, children: [
    { path: '', component:HomeComponent },
    { path: 'blog', component:BlogComponent },
    { path: 'blog/new', component: NewBlogComponent },
    { path: 'settings', component: SettingsComponent }
  ]},
  { path: 'login', component: LoginComponent }
]
...
@NgModule({
    ...
    providers: [LoginService, AuthGuard]
})
...
```
