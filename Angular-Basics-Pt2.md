## Passing Data to child components

```javascript
import { Component } from '@angular/core';
@Component({
    selector:'app-parent',
    templateUrl: './parent.html'
})
export class ParentComponent {
    parentdata = 'Some Parent Data';
    anotherParentData = 'Alt Parent Data';
    constructor(){};
}
```
```html
<!-- parent.html -->
<div class="block">
    <app-child-component [variable]="parentData" [altName]="anotherParentData"></app-child-component>
</div>
```

```javascript
import { Component, Input } from '@angular/core'
@Component({
    selector: 'app-child-component',
    templateUrl: './child.html'
})
export class ChildComponent {
    @Input() variable: string;
    // aliasing
    @Input('altName') anotherVariable: string;
    constructor(){}
}
```
```html
<!-- child.html -->
<p>Variable Value: {{ variable }}</p>
<p>AnotherVariable Value: {{ anotherVariable }}</p>
<-- Output 
Variable Value: Some Parent Data
Another Variable Value: Alt Parent Data
-->
```

## Listen to custom Events

```javascript
import {Component} from '@angular/core';
@Component({
    selector: 'app-parent',
    templateUrl: './parent.html'
})
export class ParentComponent {
    constructor(){}
    triggerParentAction(data){
        // do something
        console.log(data)
    }
}
```
```html
<!-- parent.html -->
<div class="row">
    <app-child (customEventFiredEmitter)="triggerParentAction($event)"></app-child>
</div>
```  


```javascript
import { Component } from '@angular/core';
@Component({
    selector: 'app-child',
    templateUrl: '/child.html'
})
export class ChildComponent {
    @Output() customEventFiredEmitter = new EventEmitter<boolean>(); // use @Output('alias') for aliasing
    constructor(){}
    triggerCustomEvent(){
        this.customEventFiredEmitter.emit(true) // or you can pass any value just change "new EventEmitter<DATATYPE>()"
    }
}
```
```html
<!-- child.html-->
<button (click)="triggerCustomEvent()">Trigger</button>
```

## Template Reference

```javascript
import { Component, ViewChild } from '@angular/core';
@Component({
    selector: 'app-tpl-ref',
    templateUrl: './template-ref.html'
})
export class Component{
    @ViewChild('inputRefNameViewChild') viewChildRef: ElementRef;
    constructor(){

    }
    getInputValue(el){
        el.nativeElement.value;
        // Get the element using viewchild
        this.viewChildRef.nativeElement.value
    }
}
```
```html
<!-- template-ref.html -->
<input type="text" #inputRefName />
<input type="text" #inputRefNameViewChild>
<button (click)="getInputValue(inputRefName)"></input>
```

## Display content using ng-content

```javascript
import { Component } from '@angular/core';
@Component({
    selector: 'app-parent',
    templateUrl: './parent.html'
})
export class Component{   
    constructor(){

    }
}
```
```html
<!-- parent.html -->
<app-child>
<p>I want to display this component</p>
</app-child>
```
```javascript
import { Component } from '@angular/core';
@Component({
    selector: 'app-child',
    templateUrl: './child.html'
})
export class Component{   
    constructor(){

    }
}
```
```html
<!-- child.html -->
<div class="row">
    <div class="col-md-12"><ng-content></ng-content></div>
</div>
```
