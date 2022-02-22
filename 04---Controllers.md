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