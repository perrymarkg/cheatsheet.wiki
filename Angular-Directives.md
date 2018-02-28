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
<!-- output the result with the <p> tag having a background color of #ddd-->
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
<!-- output the result with the <p> tag having a background color of red-->
```

## Using HostListener on a directive

use `HostListener` to listen to events on a directive

```javascript
import { Directive, ElementRef, OnInit, Renderer2, HostListener } from '@angular/core';

@Directive({
    selector: 'appHLDemoDirective' 
})
export class HostListenerDemoDirective implements OnInit{
    constructor(private el: ElementRef, private renderer: Renderer2){}
    ngOnInit(){
        this.renderer.setStyle(this.el.nativeElement, 'background-color', 'red')
    }
    @HostListener('mouseenter') mouseEnterFunc(eventData: Event) {
        this.renderer.setStyle(this.el.nativeElement, 'background-color', 'green')
    }
    @HostListener('mouseleave') mouseLeaveFunc(eventData: Event){
        this.renderer.setStyle(this.el.nativeElement, 'background-color', 'orange')
    }
}
```

to use this directive on an html element

```html
<div class="test"><p appHLDemoDirective>Style this using hostlistener 2</p></div>
<!-- 
output the result with the <p> tag having an initial background color of red
then change to green on hover
then change to orange on hover out
-->
```

`@HostListener('args')` takes an argument of string which should be an event that it can listen to. i.e. `click`
```javascript
// sample implementation on click
@HostListener('click') clickEventFunct(event: Event){//do something here}
```

## Handle Async Data

implement `OnChanges` lifecycle hook to listen for changes when handling async data.

```javascript
import { Directive, ElementRef, OnInit, Renderer2, Input, OnChanges } from '@angular/core';
import { Router } from '@angular/router';

@Directive({
    selector: 'dashboard-title' 
})
export class TitleDirective implements OnInit, OnChanges{
    @Input() title: string;
    constructor(private el: ElementRef, private router: Router, private render: Renderer2){}
    ngOnInit(){
        this.getCurrentUrl();
        if( this.title )
            this.render.setProperty(this.el.nativeElement, 'innerHTML', '<h2>' + this.title + '</h2>');
        else
            this.render.setProperty(this.el.nativeElement, 'innerHTML', '<h2>' + this.getCurrentUrl() + '</h2>');
    }
    ngOnChanges(){
        this.render.setProperty(this.el.nativeElement, 'innerHTML', '<h2>' + this.title + '</h2>');
    }
    
    getCurrentUrl(){
        return this.router.url.split('/').pop();
    }
}
```