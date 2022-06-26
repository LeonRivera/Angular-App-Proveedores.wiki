Welcome to the Angular-App-Proveedores wiki!

***

Mat Tab Nav Bar with child routes [Implementation]


We are going to use mat-tab-nav-bar instead of the classic mat-tab element
`
<mat-card class="example-card">
  <mat-card-header class="mch">
    <nav  mat-tab-nav-bar [tabPanel]="tabPanel">
      <a mat-tab-link 
      *ngFor="let link of links"
      (click)="activeLink = link"
      [active]="activeLink == link"
      [routerLink]="link">{{link}}</a>
    </nav>
    <mat-tab-nav-panel #tabPanel></mat-tab-nav-panel>
  </mat-card-header>
  <router-outlet #outlet="outlet"></router-outlet>
</mat-card>
`
_logrouter.component.html_

`  //links in the app-routing-module
  links = ['Login', 'Register'];
  activeLink = this.links[0];
`

_logroute.componen.ts_

`const routes: Routes = [
  {path: '', pathMatch: 'full', redirectTo:'lgr/Login'},
  {path: 'lgr',component: LogrouterComponent, children: [ 
    {path: 'Login', component: LoginComponent},
    {path: 'Register', component: FormUsersComponent}
  ]},
`

_app-routing.module.ts_





