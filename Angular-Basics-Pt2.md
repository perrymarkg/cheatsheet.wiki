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