## Installation

1. `ng new sample-application --routing --style css`
2. `npm i adal-angular4 --save`
3. Edit `environments.ts`:

```js
export const environment = {
  ...
  config: {
    tenant: '...',
    clientId: '...',
    redirectUri: window.location.origin + '/',
    postLogoutRedirectUri: window.location.origin + '/',
    popup: true,
  },
  ...
}
```

4. `ng g g core/authentication/auth`
5. `ng g c core/home`
6. Update `app.module.ts`:

```js
@NgModule({
  declarations: [AppComponent, HomeComponent],
  imports: [BrowserModule, AppRoutingModule, HttpInterceptorModule],
  providers: [
    AdalService,
    AdalGuard,
    { provide: HTTP_INTERCEPTORS, useClass: AdalInterceptor, multi: true },
  ],
  bootstrap: [AppComponent],
})
export class AppModule {}
```
7. Update the AppRoutingModule:

```js
const routes: Routes = [
  {
    path: '',
    redirectTo: 'home',
    pathMatch: 'full',
    canActivate: [AuthGuard],
  },
  {
    path: 'home',
    component: HomeComponent,
    canActivate: [AuthGuard],
  },
]

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule],
})
export class AppRoutingModule {}
```
8. Update `auth.guard.ts`:

```js
import { Injectable } from '@angular/core'
import {
  ActivatedRouteSnapshot,
  CanActivate,
  CanActivateChild,
  CanLoad,
  Route,
  RouterStateSnapshot,
  UrlSegment,
} from '@angular/router'
import { AdalGuard, AdalService } from 'adal-angular4'
import { Observable } from 'rxjs'

@Injectable({
  providedIn: 'root',
})
export class AuthGuard implements CanActivate, CanActivateChild, CanLoad {
  constructor(private adalService: AdalService, private adalGaurd: AdalGuard) {}

  canActivate(
    next: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean> | Promise<boolean> | boolean {
    console.warn('loading can activate')
    const canActivate = this.adalGaurd.canActivate(next, state)

    return canActivate ? true : this.login(next, state)
  }

  canActivateChild(
    next: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): boolean | Observable<boolean> | Promise<boolean> {
    return this.canActivate(next, state)
  }

  canLoad(route: Route, segments: ReadonlyArray<UrlSegment>): Observable<boolean> | Promise<boolean> | boolean {
    return this.canActivate(null, null)
  }

  private login(
    next: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean> | Promise<boolean> | boolean {
    this.adalService.login()
    return this.adalGaurd.canActivate(next, state)
  }
}
```

9. Enjoy