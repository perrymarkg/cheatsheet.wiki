### Submit ReactiveForm form from a parent component

The Child Component
```javascript

...
@Component({
    selector: 'app-form',
    template: `
    <form
    [formGroup]="testForm"
    (submit)="submit()"
    #form="ngForm"
    #formElement
>
    <mat-form-field class="example-full-width">
        <input matInput placeholder="Email" formControlName="email">
        <mat-error *ngIf="testForm.get('email').hasError('email') && !testForm.get('email').hasError('required')">
            Please enter a valid email address
        </mat-error>
        <mat-error *ngIf="testForm.get('email').hasError('required')">
            Email is <strong>required</strong>
        </mat-error>
    </mat-form-field>
    <button #btnSubmit>Submit</button>
</form>
    `
})
export class FormChildComponent implements OnInit {
    
    form;
    constructor(private _formBuilder: FormBuilder){}

    ngOnInit(){
       this.form = this._formBuilder.group({ email: new FormControl('', Validators.required)})
    }

    @ViewChild('formRef') form: FormGroupDirective;
   
    // Call this method from parent component to trigger sending of form
    triggerSubmit() {
        this.form.ngSubmit.emit()
       // You need to cast as any because typescript will complain submitted is a readonly property
       (this.form as any).submitted = true; 
    } 

}

```

The Parent component

```javascript

@component({
    selector: 'app-parent',
    template: `
        <app-form></app-form>
        <button (click)="submitChildForm()"></button>
    `
})
export class ParentComponent {

    @ViewChild(FormChildComponent) formComponent: FormChildComponent
    
    submitChildForm(){
        // Call the method on the child component that triggers the form to submit
        this.formComponent.triggerSubmit();
    }
    
}

```