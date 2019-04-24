### NgModules
* NgModules are the units of compilation. They tell Angular how components should be compiled.
* Similar to ES module they have declarations, imports, and exports.
* Every component belongs to a NgModule.
* Bootstrap and entry components are configured in NgModules.
* NgModules configure dependency injection.
* NgModules are used to bootstrap applications.
* NgModules are used to lazy load code.

### Components and Directives
Data flows into a component via input properties. 

Data flows out of a component via output properties.

We use **@Input()** and **@Output()**, when we instantiate a component in your application.

We can set input properties using property bindings, through square brackets.

We can subscribe to output properties using event bindings, through parenthesis.

A component is a directive with a template.

We can register providers in Component Decorator or in module(NgModule) decorator.

### Forms
**FormsModule** implements AngularJS-style form handling. We create a form by placing directives in the template. We then use data bindings to get data in and out of that form.

ReactiveFormsModule is another take on handling input, where we define a form in the component class and just bind it to elements in the template. We tend to use reactive programming to get data in and out of the form, hence the name "reactive".

@angular/forms provides a set of primitives for modelling forms: **FormControl**, **FormGroup**, and **FormArray**

A FormControl has a value, status, and a map of errors

    const c = newFormControl('Init Value', Validators.required);
    expect(c.value).toEqual('Init Value');
    expect(c.errors).toEqual(null); //null means 'no errors'
    expect(c.status).toEqual('VALID');`

FormGroup is a fixed-size collection of controls, a record

    const c = new FormGroup({
        login: new FormControl(''),
        password: new FormControl('', Validators.required)
    });
    expect(c.value).toEqual({login: '', password: ''});
    expect(c.errors).toEqual(null);
    expect(c.status).toEqual('INVALID');

In View/Template file

    <div [formGroup]="formGroupName"> <!-- form group name is assigned to this. -->
    <input formControlName="title" placeholder="Title"> <!-- //form control name is assigned  -->
    </div>

### Component lifecycle hooks

OnInit interface has a hook method named ngOnInit() that Angular calls shortly after creating the component.Called only once.

**ngOnChanges()**

Respond when Angular (re)sets data-bound input properties. The method receives a SimpleChanges object of current and previous property values.
Called before ngOnInit() and whenever one or more data-bound input properties change.

**ngOnDestroy()**

Cleanup just before Angular destroys the directive/component. Unsubscribe Observables and detach event handlers to avoid memory leaks. Called just before Angular destroys the directive/component.

**Credits**

[Angular](http://angular.io/)

[Essential Angular](https://leanpub.com/essential_angular)