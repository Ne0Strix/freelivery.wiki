`client/src/app`
* `/app.config.ts`: 
  * `withInterceptors([authenticatorInterceptor, serverErrorInterceptor])`
  * intercept HTTP-calls in the given order on sending, responses in reverse
  * clone requests as they're immutable
* `/app.routes.ts`:
  * `loadChildren()` implements lazy-loading; they given routes will only be downloaded when the Router routes to them
  * `canActivate` verifies if a user is logged in. If not it will redirect to the login page, otherwise it verifies if the user has the given permission in the JWT-token.

`client/src/core`
* `/model/`: mirrors the model classes from the server (manually) in the corresponding `<domain>.model.ts`
* `/services`
  * `authentication.service.ts`:
    * defines the `JwtPayload` which contains expiration-time, username, email and roles
    * stores the token in the [local storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)

`server/src/routes`
* `/auth.routes.ts`:
  * verifies user credentials and
  * creates a JWT-token containing expiration, username, email and roles




Sources:
* lazy-loading [1](https://v17.angular.io/guide/lazy-loading-ngmodules) & [2](https://angular.dev/guide/routing/define-routes#lazily-loaded-components-and-routes)
* [error-interceptor](https://dev.to/cezar-plescan/error-handling-with-angular-interceptors-2548)
* [JWT Auth in Angular](https://blog.angular-university.io/angular-jwt-authentication/)