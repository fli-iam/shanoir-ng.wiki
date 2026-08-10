## Definitions

* **Entity** : A persistent business object, stored in the database (e.g. Dataset, Subject...).  
* **Role** : A connected user has 3 possible levels of clearance : USER, EXPERT, ADMIN. Users usually do basic tasks like importing of downloading data. Experts are users that often organize data by creating studies, equipments, etc. Admin is a role reserved to the development team.

## The Table component

TableComponent is a custom-made solution to display tables in Shanoir. 

### Inputs

Two inputs are mandatory :

* **getPage** : a function that must be provided so the table have the ordered elements to display at the given page. It takes a `Pageable` (that contains the page number, the sorting and even a filter) as an argument and returns a `Page`. Those classes are largely inspired by the Spring pagination API [see Spring documentation](https://docs.spring.io/spring-data/rest/reference/paging-and-sorting.html)

* **columnDefs** : the configuration of the columns : mapping with the entity fields, how to display the values, etc. All the possibilities are documented in the type definition : [ColumnDefinition](/shanoir-ng-front/src/app/shared/components/table/column.definition.type.ts)

### Preferences auto saving

A table's user configuration (page size, displayed columns, column width) is stored in the localstorage for each table and reload each time the table is displayed. Each table is identified by an hash generated from the columns configuration (columnDef var).

## Entity view / edit / create

Shanoir allows to create, view and edit various entities*. To do so, each entity has it's own dedicated component with it's specific fields and features. But in order to reduce redundancy of the code, they all are implementing one single abstract class : **EntityComponent**.

### Mode

Entity pages have 3 modes : **create, view** and **edit**. The mode can be either set by the url (i.e. /dataset/edit/1) or with `@Input() mode` if the component is embedded in another one.

### Setting the routing configuration

Entity components usually have one route per mode. It's configured in `app-routing.module.ts`. Here an example for the entity Coil :
```typescript
{
    path: 'coil/details/:id',
    component: CoilComponent,
    data: { mode: 'view' },
},
{
    path: 'coil/edit/:id',
    component: CoilComponent,
    data: { mode: 'edit' },
    canActivate: [AuthAdminOrExpertGuard],
},
{
    path: 'coil/create',
    component: CoilComponent,
    data: { mode: 'create' },
    canActivate: [AuthAdminOrExpertGuard],
},
```

note : `canActivate: [AuthAdminOrExpertGuard]` allows to block the opening of this page depending of the role* of the user*.

### Implementing an entity component

Here we describe the minimal contract an entity component implementation must fulfill.

* In the constructor, call `super(route)` with route an injected `ActivatedRoute` so the abstract component can read the current url parameters
* Implement `protected getRoutingName(): string` and return the path you use in `app-routing.module.ts` for this entity. It allows the abstract layer to build relative routes and other stuff.
* The get and set you might see on the implementations are optional. In an entity component, the current component object instance is stored in a variable named `entity`. Those get / set allows you to use a "better" name as an alias for the entity variable in your component code. For example here you will be able to use the `coil` variable instead of just `entity` :
```
get coil(): Coil { return this.entity; }
set coil(coil: Coil) { this.entity = coil; }
```
* Implement `getService(): EntityService<T>` by returning a service implementing the abstract service layer. It pairs with the abstract component layer to avoid code redundancy with the basic calls (fetch entity, update, delete...) 
* Implement `protected getTreeSelection: () => Selection` to help the tree view go to the correct node when an entity details are displayed. See [TODO]
* Implement `initView(): Promise<void>`, `initEdit(): Promise<void>` and `initCreate(): Promise<void>`. Those are called at the component initialization after the entity is loaded. It is used to load data like a list of options for a select box. This data can differ depending on the mode (see [TODO]).
* Implement `buildForm(): UntypedFormGroup` by returning a form object configuring the edit/create form for this entity type. :warning: :warning: :warning: The field names must match the entity properties names !!! (because we implemented an automatic binding with the model with proxies).

### Advanced options

#### Create a child entity on the fly

When creating or editing an entity, the user might have to select one child entity among a given list. For example, in the examination form the user must choose a subject in the available subject list to link with that examination. But sometimes the user wants to create immediately a new subject and select it. 

The abstract layer manages it. To start the child (also called attribute) creation, call `this.navigateToAttributeCreateStep('/<entity-routing-name>/create', '<attribute-name>')` inside your component's code.

This will open another page for the child creation, will deal with breadcrumbs, navigation, will restore the current form state and will automatically select the fresh property value.

#### After-save validation

In your angular form object you can set stock validators, custom validators that you would write and even custom asynchronous validators that would make a request to the server at each change. Please see the Angular documentation about this.

The abstract layer provides another validation possibility : a validation message that occurs only after a save has failed. For example, when the name of your new study is already taken but you want or can only check it by returning an error message to the "save" http request. Use this :

this.registerOnSubmitValidator(<error-name>, <property-name>, <error-field-name>?);

The error name (and optionally the error field name) have to be coordinated with the Rest API error message.

#### Entity promise

If you need to perform any action as soon as the entity object is loaded, you can use `this.entityPromise`. Just subscribe to it's completion anywhere with `.then`.


### HTML template

The html file for an entity component implementation should follow some rules to be integrated smoothly in the front app.

#### Structure

```html
<div #formContainer class="content-component">
    @if (form) {
        <form [formGroup]="form" class="max-content" novalidate [class.disabled]="footerState.loading">
            <div class="layout">
                <form-footer
                        [state]="footerState"
                        (save)="save()"
                        (edit)="goToEdit()"
                        (delete)="delete()"
                        (dismiss)="goToView()"
                        (back)="goBack()">
                    <!-- put any custom buttons here -->
                    <button>My custom button<button>
                </form-footer>
                <span>
                    @switch (mode) {
                        @case ('view') {
                            <h2 class="header command-zone">Details on coil</h2>
                        }
                        @case ('edit') {
                            <h2 class="header command-zone">Edit coil</h2>
                        }
                        @case ('create') {
                            <h2 class="header command-zone">Create coil</h2>
                        }
                    }
                </span>
                <fieldset>
                    <ol>
                        <li>
                            <label>Name</label>
                            <span class="right-col">
                                @switch (mode) {
                                    @case ('view') {
                                        {{ coil.name }}
                                    }
                                    @default {
                                        <input type="text" id="name" formControlName="name" />
                                    }
                                }
                            </span>
                        </li>
                        <li>
                            <label>Acquisition Center</label>
                            <span class="right-col">
                                @switch (mode) {
                                    @case ('view') {
                                        <a [routerLink]="['/center/details/', coil.center?.id]">
                                            {{ coil.center?.name }}
                                        </a>
                                    }
                                    @default {
                                        <select-box (newClick)="openNewCenter()" formControlName="center" [optionArr]="centers"></select-box>
                                        <!-- Form error message management -->
                                        @if (hasError('center', ['required'])) {
                                            <label
                                                animate.enter="slide-down-error"
                                                animate.leave="slide-up-error"
                                                class="form-validation-alert"
                                                i18n="Coil detail|Center required error@@coilDetailCenterRequiredError">
                                                Center is required!
                                            </label>
                                        }
                                    }
                                }
                            </span>
                        </li>
                    </ol>
                </fieldset>
            </div>
        </form>
    }
</div>
```

### Buttons management

#### Show / hide the edit button

Override the method `public async hasEditRight(): Promise<boolean>` to show or hide the "Edit" button.

#### Show / hide the delete button

Override the method `public async hasDeleteRight(): Promise<boolean>` to show or hide the "Delete" button.

#### Add a custom button

To add a button for the implemented entity type, just put it inside the `<form-footer></form-footer>` tags. See [Structure](*structure) for an example.

### Abstract layer useful information

#### Binding model <-> form

Historically the form was bind to the model with the `[(ngModel)]` keyword. But it's now a bad practice to use it along with reactive forms. So in order to respect that without rewriting the whole abstract layer, we designed a home made 2 ways binding mechanism that automatically binds the model with the form providing the property names are the same as the form control names.

**For the model -> form way** the mechanism is based on proxies (wrapper around a class that is transparent to the programmer). When a property of the entity is set, the form object is updated.

**For the form -> model way** we use the form object events. When a form field value is updated, the corresponding entity field is set.

It works recursively with sub properties if you use sub form groups in your form.


## Entity lists

Lists of entities are the other type of page that have many implementations in Shanoir. We also use abstract layers to avoid code redundancy.

Entity lists use the Shanoir [table component](#the-table-component)

The first objective here is to deal with pagination. There are two situations. For many entity types there never will be too many objects, for example studies or centers. In this case the front app can load once every object from the database (according to the user's rights) and deal with the pagination into the browser. In other cases the amount of data is enormous and the pagination has to be done in the data access layer.

There is one generic abstract class for all the situations and one additional abstract class for the browser pagination cases : 

* Server-side pagination : `EntityListComponent<T>` -> `MyEntityListComponent`
* Browser-side pagination : `EntityListComponent<T>` -> `BrowserPaginEntityListComponent<T>` -> `MyEntityListComponent`

### Server-side pagination

Server-side pagination entity lists implement directly `EntityListComponent<T>`.

Abstract methods to implement :

* `abstract getService(): EntityService<T>` should return the implementation of a Shanoir service for this entity type
* `abstract getPage(pageable: Pageable): Promise<Page<T>>` should provide the pagination logic. In this context, it might just forward the request to the back end.
* `abstract getColumnDefs(): ColumnDefinition[]` should give the columns configuration
* `abstract getCustomActionsDefs(): any[]` if needed, should configure additional commands for the table that will appear as buttons at the top of the table.

#### HTML example

Here is an example of a html file for a server-side pagination entity list component : 

```html
<shanoir-table
    #table
    [getPage]="getPage.bind(this)"
    [columnDefs]="columnDefs"
    [customActionDefs]="customActionDefs"
    [rowRoute]="getRowRoute.bind(this)"
    [browserSearch]="false"></shanoir-table>
```

### Browser-side pagination

Browser-side pagination entity lists implement `BrowserPaginEntityListComponent<T>`. It provides logic for paging an entire object list previously loaded.

The methods to implement are the same except getPage is already dealt with, instead you will have to implement : 

* `abstract getEntities(eager?: boolean): Promise<T[]>` should return the whole list of objects to be paginated.

## Entity services

Entity components and entity list components rely on matching entity services. 

### Minimal contract

Implementing `EntityService<T extends Entity>` asks to implement those : 

* `API_URL: string` is the REST API root url that matches this entity
* `getEntityInstance(entity?: T): T` must return a new and empty instance of the entity class. It's useful to cast the simple objects that we got from http requests into real entities with their right class and methods. See [Entity mapping](#entity-mapping)

### Basic features

The service layer provides classic operation like :
* `getAll(): Promise<T[]>`
* `delete(id: number): Promise<void>`
* `get(id: number): Promise<T>`
* `create(entity: T): Promise<T>`
* `update(id: number, entity: T): Promise<void>`

### Entity mapping

As the result we get from the Angular http service are untyped js objects we may want to transform it to real instances of our model. Else if we try to call an entity class method on those objects, an exception will be thrown as the method doesn't exist in an untyped basic object.

By default the abstract service class provides two mapping methods to address that :

```typescript
protected mapEntity = (entity: any, quickResult?: T, _mode: 'eager' | 'lazy' = 'eager'): Promise<T> => {
    return Promise.resolve(this.toRealObject(entity));
}

protected mapEntityList = (entities: any[], _quickResult?: T[]): Promise<T[]> => {
    return Promise.resolve(entities?.map(entity => this.toRealObject(entity)) || []);
}
```

With toRealObject a method that rely on `Object.assign` to transform a `any` to a `T`. 

## DAO & mapping

The json exchanges between the backend and the frontend often cannot carry full objects instances because of the circular dependencies and because the messages would be too big. So we use data access objects (DAO).

* For the mapping DAO -> model, the conversion should occur at the service level. We can even override `mapEntity` and `mapEntityList` and call the DAO service.
* For the mapping model -> DAO, the conversion should also occur at the service level, just before calling a POST or PUT request.

## Breadcrumbs

The breadcrumbs in Shanoir hold two functions : displaying the breadcrumbs and restore / transfer data during the navigation between pages.

## Tree view

Shanoir provides a tree view of a study data. The code is based on two different things :
* The custom made `<node>` component
* A tree model composed of embedded objects that extend the `ShanoirNode` class

### Architecture of an entity node component 

Let's take the example of `<study-node>`. It takes a `StudyNode` (extends `ShanoirNode`) as input.

* `<study-node>` (the component that contains the graphical study node)
    * `<node>` (display the study node on screen)
        * `<node>` (subjects level)
            * `<subject-node>` (subject 1)
            * `<subject-node>` (subject 2)
            * `<subject-node>` (subject 3)
        * ...