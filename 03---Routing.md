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