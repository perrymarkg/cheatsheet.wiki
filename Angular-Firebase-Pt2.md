# CRUD Operations

Create `services.db.service` 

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

    updatePage(id: string, page: PageModel){
        return this.af.list('pages').update(id, page)
    }

    deletePage(id: string){
        return this.af.list('pages').remove(id)
    }

}
```

## List Items

Create `dashboard/blog/blog.component.ts`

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

Create `dashboard/blog/blog.component.html`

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

