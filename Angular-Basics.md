## Standard Component Setup

```javascript
import { Component } from '@angular/core';

@Component({
    selector: 'app-standard', // the selector for this component
    templateUrl: './standard.html', 
    styleUrls: ['./standard.css']
})
export class StandardComponent {
    constructor(){}
}
```

## Property Binding

Binding to an html property

```javascript
import { Component } from '@angular/core';

@Component ({
    selector:'property-binding',
    templateUrl:'./property-binding.html'
})
export class PropetyBindingComponent {
    imageFile:string = '';
    disableText:boolean = false;
    constructor(){}
    toggleImage(){
        this.imageFile = 'http://imagefile.jpg';
    }
    toggleDisableText(){
        this.disableText = !this.disableText;
    }
}
```

```html
<!-- property-binding.html -->
<img [src]="imageFile" />
<input type="text" [disabled]="disableText" />
<button (click)="toggleImage()">Toggle Image</button>
<button (click)="toggleDisableText()">Disable Text</button>
```
