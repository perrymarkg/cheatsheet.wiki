## Template Driven Form

To use angular forms import `import { FormsModule } from '@angular/forms';` in the `app.module.ts` and add it to the `imports[]` array.

```javascript
import { Component, OnInit } from '@angular/core';
import { NgForm } from '@angular/forms';

@Component({
  selector: 'app-new-blog',
  templateUrl: './new-blog.component.html',
  styleUrls: ['./new-blog.component.css']
})
export class NewBlogComponent implements OnInit {

  title: string;
  content: string;

  constructor() { }

  ngOnInit() {
  }

  onSubmit( form: NgForm ){
    console.log(form);
    if( form.valid ){
      // Override values on the form
      form.setValue({
        title: 'New Title',
        content: 'new content'
      })
      form.controls['content'].setValue('testing')
      form.reset()
    }
    else {
      // do something
    }
  }

}
```

```javascript
    form.setValue({
        title: 'New Title',
        content: 'new content'
    })
```

This will allow to set new values to the form. All form inputs must be passed as a key value pair.

```javascript
form.controls['content'].setValue('testing')
```
Set the value of form inputs individually.

```javascript
form.reset()
```
clear all input values

For the html template 

```html
<!-- new-blog.component.html -->
<form action="" class="row" (ngSubmit)="onSubmit(formRef)" #formRef="ngForm">
  <div class="col-md-6 col-sm-12">
      <div class="form-group ">
        <label for="">Title</label>
        <input 
          type="text" 
          class="form-control" 
          [(ngModel)]="title" 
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
        [(ngModel)]="content" 
        name="content"
        #contentRef="ngModel"
      ></textarea>
    </div>
  </div>
  <div class="col-md-12 text-right">
    <button class="btn btn-primary" [disabled]="!formRef.valid">Save</button>
  </div>
</form>
```

##### Form attributes

```
<form action="" class="row" (ngSubmit)="onSubmit(formRef)" #formRef="ngForm">
```

**`(ngSubmit)="onSubmit(formRef)"`** - bind the form submit event to a function that will handle the submit action. Pass the template reference `formRef` as an argument to access the form attributes from the function.

**`#formRef="ngForm"`** - add a template reference and assign it to the **`ngForm`** directive. 

**`NgForm`** - directive supplements the form element with additional features. It holds the controls you created for the elements with an ngModel directive and name attribute, and monitors their properties, including their validity. It also has its own valid property which is true only if every contained control is valid.

##### Input Attributes

```html
        <label for="">Title</label>
        <input 
          type="text" 
          class="form-control" 
          [(ngModel)]="title" 
          name="title"
          required
          #titleRef="ngModel" />
          <div [hidden]="titleRef.valid || titleRef.pristine">
            Title Is Required
          </div>
```

**`[(ngModel)]="title"`** - assign two-way data-binding to the title variable

**`name="title"`** - this is a required attribute when using two-way data-binding.

**`#titleRef="ngModel"`** - create a template reference and assign it to `ngModel`, this allows angular to add additional properties to this input which can then be accessed later on. 

**`<div [hidden]="titleRef.valid || titleRef.pristine">`** - access the input via template reference and access the new properties added by `ngModel` and bind it to the `[hidden]` attribute.

##### Button Disabled

```html
<button class="btn btn-primary" [disabled]="!formRef.valid">Save</button>
```
bind the `formRef.valid` property to the disabled attribute to allow sending the form only when all form validations are met.


## Reactive forms

Start by importing `import { ReactiveFormsModule } from '@angular/forms';` and adding `ReactiveFormsModule` in the `imports[]` array of `app.module.ts`

```javascript
import { Component, OnInit } from '@angular/core';
import { FormGroup, FormControl, Validators } from '@angular/forms';

@Component({
  selector: 'app-settings',
  templateUrl: './settings.component.html',
  styleUrls: ['./settings.component.css']
})
export class SettingsComponent implements OnInit {
  
  settingsForm: FormGroup;
  constructor() { }

  ngOnInit() {
    // Setup the form
    this.settingsForm = new FormGroup({
      // Formgroup nesting
      generalSettings: new FormGroup({
        // FormControl(), first argument will be the value, second will be the validators for the FormControl
        blogName: new FormControl('', Validators.required ),
        blogTitle: new FormControl(),
        blogLogo: new FormControl()
      }),
      // Non-nested inputs
      showBlogName: new FormControl(),
      useSidebar: new FormControl()      
    })
    // Set the values for all the form input
    this.settingsForm.setValue({
      generalSettings: {
        blogName: 'My Blog',
        blogTitle: 'Angular Blog',
        blogLogo: 'https://angular.io/assets/images/logos/angular/logo-nav@2x.png'
      },
      showBlogName: false,
      useSidebar: true
    })
    // Set the value for a single input
    this.settingsForm.patchValue({
      generalSettings: {
        blogTitle: 'My Angular Blogs' 
      }
    })
  }
  onSubmit(){
    // Retrieve all the values.
    this.settingsForm.value.generalSettings.blogName
    this.settingsForm.value.generalSettings.blogTitle
    this.settingsForm.value.generalSettings.blogLogo
    this.settingsForm.value.useSidebar
  }

}
```

```html
<!-- settings.component.html -->
<div class="row">
  <div class="col-md-12">
    <form class="form" [formGroup]="settingsForm" (ngSubmit)="onSubmit()">
      <div class="group-wrapper" formGroupName="generalSettings">
        <h4>General</h4>
        <div class="form-group">
          <label>Blog Name</label>
          <input type="text" class="form-control" formControlName="blogName" />
          <div class="error" 
            [hidden]="settingsForm.get('generalSettings.blogName').value || settingsForm.pristine">
            Blog Name Required
          </div>
        </div>
        <div class="form-group">
          <label>Blog Title</label>
          <input type="text" class="form-control" formControlName="blogTitle" />
        </div>
        <div class="form-group">
          <label>Logo Image (URL)</label>
          <input type="text" class="form-control" formControlName="blogLogo" />
        </div>
      </div>
      <h4>Front End</h4>
      <div class="form-group">
          <div class="custom-control custom-checkbox">
            <input type="checkbox" class="custom-control-input" id="showBlog" formControlName="showBlogName">
            <label class="custom-control-label" for="showBlog">Show blog name on header</label>
          </div>
          <div class="custom-control custom-checkbox">
            <input type="checkbox" class="custom-control-input" id="useSidebar" formControlName="useSidebar">
            <label class="custom-control-label" for="useSidebar">Use Sidebar</label>
          </div>
      </div>
      <button class="btn btn-primary" [disabled]="settingsForm.invalid">Save</button>
    </form>
  </div>
</div>
```



