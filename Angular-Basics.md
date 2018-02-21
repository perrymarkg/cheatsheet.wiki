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

## Event Binding

bind or listen to an event fired

```javascript
import { Component } from '@angular/core';

@Component ({
    selector:'event-binding',
    templateUrl:'./event-binding.html'
})
export class PropetyBindingComponent {
    constructor(){}
    onButtonClick(){
        // perform operations
    }
}
```
```html
<button (click)="onButtonClick()">Perform Button Click</button>
```

`(click)="onButtonClick()"` is similar to `onClick="onButtonClick()"` for javascript.

Other events
```
(blur)
(change)
(click)
(copy)
(cut)
(dblclick)
(focus)
(keydown)
(keypress)
(keyup)
(mousedown)
(mouseenter)
(mouseleave)
(mousemove)
(nmouseover)
(mouseup)
(paste)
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
