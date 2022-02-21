FWCloud routes handlers are split up in two different designs:

1) The legacy part which follows a callback design (following express documentation)

2) A new part which uses TypeScript and an object oriented design following the Model-View-Controller pattern.

In this documentation, the MVC pattern is explained.

## Routing

First, when we want to create a new route, we must define it in the routes file located at `src/routes.ts`.

For example:

```
router.prefix('/backups', (router: RouterParser) => {
	//Backups
	router.get('/', BackupController, 'index').name('backups.index');
	router.post('/', BackupController, 'store').name('backups.store');
	router.post('/import', BackupController, 'import').name('backups.import');
	router.get('/:backup(\\d+)', BackupController, 'show').name('backups.show');
});
```

In this case, we are defining four routes, all of them using the prefix `/backups` thus the routes are:

```
GET /backups/
POST /backups/
POST /backups/import
GET /backups/:backup
```
Notice the 4th route is using a [route parameter]() with a regular expression restriction.

Each route is assigned to a controller's action (how to create them is explained later) and optionally a name is assigned to the route. The name allows us
to refer to the route without using the path which might change.


### Gates
Some routes should be available under some circunstances only (for example, user is logged in or user has the required permissions).
Gates allows you to implement this kind of behaviour. For example:

```
//routes.ts
router.gates([isLoggedIn], (router) => {
	router.prefix('/backups', (router: RouterParser) => {
	    router.get('/', BackupController, 'index').name('backups.index');
	});
});
```

```
//isLoggedIn.ts
export class isLoggedIn extends Gate {
    public async grant(request: Request): Promise<boolean> {
        if (request.session.user !== null || request.session.user !== undefined) {
            return true;
        }

        return false;
    }
}
```

In the above example, only backup route is available if a user's session is attached to the request. If no user is attached, a 401 will be returned.

## Controllers
Controllers are located under `src/controllers` and should extend `Controller` class. Every public method of a controller can be considered an action and can be used by a route.
Let's see an example:

```
//routes.ts
router.prefix('/backups', (router: RouterParser) => {
	router.get('/:backup(\\d+)', BackupController, 'show').name('backups.show');
});
```

```
// src/controllers/backups/backup.controller.ts
export class BackupController extends Controller {
    protected _backupService: BackupService;

    async make() {
        this._backupService = await app().getService<BackupService>(BackupService.name);
    }

    @Validate()
    public async show(request: Request): Promise<ResponseBuilder> {
        const backup: Backup = await this._backupService.findOneOrFail(parseInt(request.params.backup));

        return ResponseBuilder.buildResponse().status(200).body(backup);
    }

```

`show` is being used as an action for the route `[GET] /backups/:backup`. An action must use the `@Validate()` decorator which will be explained later. If an action doesn't use `@Validate()` decorator, a 501 response will be returned.

Moreover, controllers might use the `make()` method to initialize some variables during controller bootstrapping (before executing the action). Usually this method is used to load services which are used by all controller actions.

### Building the response
In order to make all controller's action use the same procedure to return a response, a helper class has been created called `ResponseBuilder`. `ResponseBuilder` works like a wrapper of the express `response` object and exposes some fluent methods so you can define the response which will be returned:

```
return ResponseBuilder.buildResponse()
	.status(200) //response will be 200
	.body(backup) // and the backup object will be returned;
```

### Input validation
Controller actions uses a validation workflow in order to validate request data (including query parameters). It uses `class-validator` under the hood.
This is done using the `@Validate(DTOClass)` decorator and `@ValidateQuery(DTOClass)` in the action method. These decorators validates request body and request query parameters respectively.
`DTOClass` argument is a class with validation decorators provided by `class-validator` on the properties you want to validate. For example:

```
//src/controllers/routing/routing-rule/dtos/copy.dto.ts

export class RoutingRuleControllerCopyDto {
    @IsArray()
    @IsNumber({}, {each: true})
    rules: number[];

    @IsNumber()
    @IsPositive()
    to: number;

    @IsEnum(Offset)
    offset: Offset;
}
```

Notice `DTOClass` argument is optional for `@Validate()` and `@ValidateQuery()`. When a `DTOClass` is not provided, validation won't be performed.
**Important:** Is mandatory at least use the `@Validate()` decorator for each action however, as explained before, you can use `@Validate()` without an argument if you don't need validation.

## Middlewares
Middlewares extends `Middleware` class and must implement `handle(req: Request, res: Response, next: NextFunction): Promise<void>` method. Middlewares are located in `src/middleware`.

`handle()` method should implement the middleware logic following the same design as an [express middleware](https://expressjs.com/en/guide/writing-middleware.html).

In order to register a middleware, a reference to the new middleware must be included in the arrays returned by `beforeMiddleware()` or `afterMiddleware()` in the `src/Application.ts` class.
`beforeMiddleware` are executed before a request is handled by the controller and `afterMiddleware()` are executed after the controller handles the request.