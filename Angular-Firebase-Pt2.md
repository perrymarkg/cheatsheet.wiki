# CRUD Operations

Configure route as

```javascript
const appRoutes: Routes = [
  { path: 'dashboard', component: DashboardComponent, children: [
    { path: '', component:HomeComponent },
    { path: 'blog', component:BlogComponent },
    { path: 'blog/new', component: NewBlogComponent },
    { path: 'blog/edit/:id', component: NewBlogComponent }    
  ]}
]
```


Create `app/services/services.db.service` 

```javascript
import { Injectable } from "@angular/core";
import { AngularFireDatabase, AngularFireList } from "angularfire2/database";

import { PageModel } from '../models/page.model'
import { ThenableReference } from "@firebase/database-types";
import { Observable } from "@firebase/util";

@Injectable()
export class DbService {

    constructor(private af: AngularFireDatabase){}

    addPage(page: PageModel): ThenableReference{
        return this.af.list('pages').push(page)
    }

    getObject(obj: string): AngularFireList<any>{
        return this.af.list(obj);
    }

    updatePage(id: string, page: PageModel):Promise<any> {
        return this.af.list('pages').update(id, page)
    }

    deletePage(id: string):Promise<any> {
        return this.af.list('pages').remove(id)
    }

}
```

## List Items

Create `app/dashboard/blog/blog.component.ts`

```javascript
import { Component, OnInit } from '@angular/core';
import { DbService } from '../../services/db.service'
import { PageModel } from '../../models/page.model'
import { Observable } from 'rxjs/Observable';
import { AngularFireList } from 'angularfire2/database';

@Component({
  selector: 'app-blog',
  templateUrl: './blog.component.html',
  styleUrls: ['./blog.component.css']
})
export class BlogComponent implements OnInit {

  object: AngularFireList<any>;
  pages: Observable<any> | boolean = false;

  constructor(private db: DbService) { }

  ngOnInit() {
    
    this.object = this.db.getObject('pages');
    this.pages = this.object.snapshotChanges().map(actions => {
      return actions.map(action => ({ key: action.key, ...action.payload.val() }));
    })
    
  }

}
```

Create `app/dashboard/blog/blog.component.html`

```html
<div class="row">
  <div class="col-md-12">
    <table *ngIf="pages | async" class="table">
      <thead>
        <tr>
          <th>Title</th>
          <th>Created</th>
          <th>Updated</th>
          <th>Status</th>
        </tr>  
      </thead>
      <tbody>
        <tr *ngFor="let page of pages | async">
          <td><a routerLink="edit/{{page.key}}">{{ page.title }}</a></td>
          <td>{{ page.created | date: 'yyyy-MM-dd hh:ss'}}</td>
          <td>{{ page.updated | date: 'yyyy-MM-dd hh:ss' }}</td>
          <td>{{ page.active ? 'Active' : 'Inactive'}}</td>
        </tr>
      </tbody>
    </table>
  </div>
</div>
```

```html
<tr *ngFor="let page of pages | async">
```  
`async` pipe automatically unwraps the data so we don't need to `subscribe()` from the `blog.component.ts` file

## Create Read Update Delete

Create `app/models/page.model.ts`

```javascript
export class PageModel {
    parent: string  = '';
    title: string = '';
    content: string = '';
    created: number = 0;
    updated: number = 0;
    active: boolean = true;
    type: 'page' | 'blog' = 'blog';
    categories: Array<string> | boolean = false;
}
```

Create `app/dashboard/blog/new-blog/new-blog.component.ts`.

this component will be re-used for updating item

```javascript
import { Component, OnInit } from '@angular/core';
import { NgForm } from '@angular/forms';
import { ActivatedRoute, Router } from '@angular/router';
import { PageModel } from '../../../models/page.model'
import { DbService } from '../../../services/db.service';
import { Observable } from 'rxjs/Observable';
import { AngularFireList } from 'angularfire2/database';

@Component({
  selector: 'app-new-blog',
  templateUrl: './new-blog.component.html',
  styleUrls: ['./new-blog.component.css']
})
export class NewBlogComponent implements OnInit {

  options = {
    show: false,
    editMode: false,
    pageTitle: 'New Blog',
    btnTitle: 'Save',
    submitDisabled: false
  }

  pageId: string;
  page: PageModel = new PageModel();
  obj: AngularFireList<any>;
  pageObj = {};

  constructor(
    private db: DbService, 
    private route: ActivatedRoute,
    private router: Router
  ) {}

  ngOnInit() {

    this.route.params
    .map( param => {
      
      if( param.id ){
        this.pageId = param.id;
        this.obj = this.db.getObject('pages/'+param.id)
        this.obj.snapshotChanges()
        .subscribe( result => {
          if( !result.length )
            this.router.navigate(['../../'], {relativeTo:this.route})
            
          result.forEach( item => {
            this.pageObj[item.key] = item.payload.val();
          })
          Object.assign(this.page, this.pageObj);
          this.options.pageTitle = 'Edit Blog';
          this.options.editMode = true;
          this.options.show = true;
          this.options.btnTitle = 'Update'
        })
      }
      else {
        this.options.show = true;
      }
      return param;

    })
    .subscribe()
  }

  onSubmit( form: NgForm ){
    if( !form.valid ){
      // send errors  
    }
    
    if( !this.options.editMode )
      this.addPage(form);
    
    if( this.options.editMode )
      this.updatePage(form);
    
  }

  addPage(form: NgForm){
    this.page.title = form.controls['title'].value
    this.page.content = form.controls['content'].value
    this.page.created = new Date().getTime()
    this.page.updated = new Date().getTime()

    this.db.addPage(this.page).then( r => {
      if( r ){
        form.reset()
        this.router.navigate(['../edit/'+ r.key], {relativeTo: this.route} );
      }
    })
  }

  updatePage(form: NgForm){
    this.options.submitDisabled = true;
    this.page.title = form.controls['title'].value
    this.page.content = form.controls['content'].value
    this.page.updated = new Date().getTime()

    this.db.updatePage(this.pageId, this.page)
    .then( error => {
      if( !error )
        this.options.submitDisabled = false;      
    })
  }

  deletePage(event){
    this.options.submitDisabled = true;
    event.preventDefault();
    this.db.deletePage(this.pageId).catch( error => {
      if( !error )
        this.router.navigate(['dashboard']);

      this.options.submitDisabled = false;
    })
  }

}
```

```javascript
ngOnInit(){...}
``` 
basically check if the `id` parameter is present then assign it to the `page` variable. Redirect if no value found.

```javascript
ngOnInit(){
    this.route.params
    .map( param => {
      ...
      return param;
    })
    .subscribe()
}
```

Use the map function to make additional process since it's not a good practice to nest subscribing to an `Observable`

```javascript
this.obj = this.db.getObject('pages/'+param.id)
```
Assign it to an object before subscribing to `snapshotChanges()` event. 

Using `this.db.getObject('pages/'+param.id).snapShotChanges().subscribe(...)` will not work

```javascript
this.obj.snapshotChanges()
        .subscribe( result => {
          if( !result.length )
            this.router.navigate(['../../'], {relativeTo:this.route})
            
          result.forEach( item => {
            this.pageObj[item.key] = item.payload.val();
          })
          Object.assign(this.page, this.pageObj);
          this.options.pageTitle = 'Edit Blog';
          this.options.editMode = true;
          this.options.show = true;
          this.options.btnTitle = 'Update'
        })
```

```javascript
...
result.forEach( item => {
    this.pageObj[item.key] = item.payload.val();
})
Object.assign(this.page, this.pageObj);
...
```
Retrieving a single item from firestore returns each key:value pairs individually with additional metadata so iterate over each item and create a temporary page object `this.pageObj` with similar key:value pair structure to the `PageModel` by assigning each items to the `this.pageObj` like so ` this.pageObj[item.key] = item.payload.val();`.

Assign the temporary page object `this.pageObject` to the page model `this.page` using `Object.assign(this.page, this.pageObj)`

***

Create `app/dashboard/blog/blog-new/blog-new.component.html`

```html
<div *ngIf="options.show">
  <div class="row">
    <div class="col-md-12">
      <dashboard-title title="{{ options.pageTitle }}"></dashboard-title>
    </div>
  </div>
  <form action="" class="row" (ngSubmit)="onSubmit(formRef)" #formRef="ngForm">
    <div class="col-md-6 col-sm-12">
        <div class="form-group ">
          <label for="">Title</label>
          <input 
            type="text" 
            class="form-control" 
            [(ngModel)]="page.title" 
            name="title"
            required
            #titleRef="ngModel" />
            <div [hidden]="titleRef.valid || titleRef.pristine">
              Title Is Required
            </div>
        </div>
    </div>
    <div class="col-md-12">
      <div class="form-group">
        <label for="content">Content</label>
        <textarea 
          cols="30" 
          rows="10" 
          class="form-control" 
          [(ngModel)]="page.content" 
          name="content"
          #contentRef="ngModel"
        ></textarea>
      </div>
    </div>
    <div class="col-md-12 text-right">
      <button 
        class="btn btn-primary" 
        [disabled]="!formRef.valid || options.submitDisabled">
        {{options.btnTitle}}
      </button>
      <button 
        class="btn btn-secondary" 
        [hidden]="!options.editMode" 
        (click)="deletePage($event)">
        Delete
      </button>
    </div>
  </form>
</div>
```