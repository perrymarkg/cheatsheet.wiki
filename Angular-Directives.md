## Create Basic Directive

**basic.directive.ts**

```javascript
import { Directive, ElementRef, OnInit } from '@angular/core';

@Directive({
    selector: 'appBasicDirective' // 'appBasicDirective' - selects an element, '[appBasicDirective]' - selects an attribute, i.e <div [appBasicDirective]></div>
})
export class BasicDirective implements OnInit{
    constructor(private el: ElementRef){}
    ngOnInit(){
        this.el.nativeElement.style.backgroundColor = "#ddd";
    }
}
```

then on `app.module.ts`  
import the created direct `import { BasicDirective } from '../directives/basic.directive'`  
add the created directive in the `declarations[]` section of the `@ngModule` decorator

**app.module.ts snippet**

```javascript
...
import { BasicDirective } from '../directives/basic.directive'
...
@ngModule({
    declarations: [BasicDirective],
    imports:[...]
    providers:[...]
    bootstrap:[AppComponent]
})
export class AppModule {}
```

to use this directive on an html element

```html
<div class="test"><p appBasicDirective>Style this using direcctive</p></div>
<!-- out the result with the <p> tag having a background color of #ddd-->
```

## Using renderer for directive

```javascript
import { Directive, ElementRef, OnInit, Renderer2 } from '@angular/core';

@Directive({
    selector: 'appBasicDirective' 
})
export class BasicDirective implements OnInit{
    constructor(private el: ElementRef, private renderer: Renderer2){}
    ngOnInit(){
        this.renderer.setStyle(this.el.nativeElement, 'background-color', 'red')
    }
}
```

to use this directive on an html element

```html
<div class="test"><p appBasicDirective>Style this using direcctive using renderer 2</p></div>
<!-- out the result with the <p> tag having a background color of red-->
```
