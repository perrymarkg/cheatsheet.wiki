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

## Event Binding Getting/Passing Data


```html
<input type="text" (input)="process($event)" />
```
**component snippet**
```
export class Component {
   ...
   process(event: Event){
       // process action
       console.log(event)
       // Get value
       event.target.value
   }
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

## Two way data binding

```javascript
import { Component } from '@angular/core';
@Component({
   selector: 'app-data-binding',
   templateUrl: './data-binding.html'
})
export class DataBindingComponent {
    yourNameVariable: string;
    constructor(){}
}
```
```html
<!-- data-binding.html -->
<input type="text" [(ngModel)]="yourNameVariable"/>
{{ yourNameVariable }}
```

then on **app.module.ts** import `import { FormsModule } from '@angular/forms';` and add the `FormsModule` to the `imports[]` array in the `@ngModule` decorator.

**app.module.ts snippet**
```javascript
...
import { FormsModule } from '@angular/forms';
@ngModule({
    declarations: [...],
    imports: [FormsModule], // add it here
    providers: [],
    bootstrap: [AppComponent]
})
export class AppModule{}
```