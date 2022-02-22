Middlewares extends `Middleware` class and must implement `handle(req: Request, res: Response, next: NextFunction): Promise<void>` method. Middlewares are located in `src/middleware`.

`handle()` method should implement the middleware logic following the same design as an [express middleware](https://expressjs.com/en/guide/writing-middleware.html).

In order to register a middleware, a reference to the new middleware must be included in the arrays returned by `beforeMiddleware()` or `afterMiddleware()` in the `src/Application.ts` class.
`beforeMiddleware` are executed before a request is handled by the controller and `afterMiddleware()` are executed after the controller handles the request.