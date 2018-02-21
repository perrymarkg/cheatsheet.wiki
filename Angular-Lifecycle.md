## Lifecycle Hooks

```javascript
import { 
    Component,
    OnInit,
    OnChanges,
    DoCheck, 
    AfterContentInit, 
    AfterContentChecked,
    AfterViewInit,
    AfterViewChecked,
    OnDestroy
} from '@angular/core';
@Component({
    selector: 'app-lifecycle',
    templateUrl: './lifecycle.html'
})
export class LifeCycleComponent implements 
    OnChanges, 
    OnInit, 
    DoCheck, 
    AfterContentInit, 
    AfterContentChecked,
    AfterViewInit,
    AfterViewChecked,
    OnDestroy {

    constructor(){console.log('constructor called')}

    ngOnChanges(){console.log('changes detected')}

    ngOnInit(){console.log('component initialized!')}
    
    ngDoCheck(){console.log('check triggered')}

    ngAfterContentInit(){console.log('content has been initialized')}

    ngAfterContentChecked(){console.log('content has been checked')}    

    ngAfterViewInit(){console.log('view has been initialized')}

    ngAfterViewChecked(){console.log('view has been checked')}

    ngOnDestroy(){console.log('component destroyed')}

}
```

see [Lifecycle hooks](https://angular.io/guide/lifecycle-hooks#lifecycle-sequence) for more info.