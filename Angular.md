Tour of Heroes<br>
https://angular.io/tutorial<br>
Work through the [quickstart tutorial](https://angular.io/guide/quickstart)<br>
Angular Docs<br>
https://angular.io/docs/<br>
- Angular Forms:<br>
  - Adding the Angular Forms Module is necessary to add a binded input field
  - In the `appmodule.ts`
    - Import angular forms: `import { FormsModule } from '@angular/forms';`
    - In the `NgModule` section `imports` add `FormsModule`
  - [See](https://stackoverflow.com/questions/38892771/cant-bind-to-ngmodel-since-it-isnt-a-known-property-of-input)<br>
- MVC:<br>
  - File `appcomponent.html`<br>
    - Write an input field:<br>
      ` <div>`<br>
      `<input type="text" [(ngModel)]="hello" />`<br>
      `</div>`<br>
    - Write a read-only field: `<h3>{{hello}}</h3>`
  - Add variable to the class file `angular.components.ts`:   `public hello: string = "Hello";`
  - When the input field is updated, then the read-only field should immediately show the same value.
- Screenshot<br>
  ![MVC pic missing](https://github.com/SeasStarsRoses/WebFrontend/blob/master/Angular/my-app/resources/Hello.png)
