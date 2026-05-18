# OpenAPI documentation with TSOA

This page explains the full workflow used by FWCloud-API to generate and maintain OpenAPI documentation.

## Scope
This process documents real API endpoints from project code and generates:
- `docs/openapi/openapi.json`
- `docs/openapi/openapi.html`

It covers both:
- Modern routes (`src/routes/routes.ts` + `src/controllers/**`)
- Legacy routes (`src/routes/**.js` documented through `src/controllers/legacy/*.legacy.controller.ts`)

## Files involved
- TSOA config: `tsoa.json`
- OpenAPI generation script: `scripts/openapi/generate-ts-openapi.cjs`
- OpenAPI introduction text: `docs/openapi/INTRODUCTION.md`
- Main scripts (`package.json`):

```
npm run openapi:tsoa:spec
npm run openapi:redoc:html
npm run openapi:redoc:build
npm run openapi:tsoa:routes
```

## Workflow
### 1) Identify the real endpoint first
Before writing documentation, find the endpoint in code:
- For modern endpoints: start in `src/routes/routes.ts` and map route -> controller action.
- For legacy endpoints: start in `src/routes/**.js` and map behavior (payload, validations, errors).

Documentation must follow runtime behavior. Do not invent endpoints only for OpenAPI.

### 2) Add/adjust TSOA decorators in the controller
Use the real controller action and add the necessary decorators:
- Class decorators: `@Route`, `@Tags`, optionally `@Security`
- Method decorators: `@OperationId`, `@Get/@Post/@Put/@Delete`, `@SuccessResponse`, `@Response`, `@Example`
- Parameter decorators when needed: `@Path`, `@Query`, `@Body`, `@Request`

Minimal example:

```ts
@Route('ping')
@Tags('ping')
@Security('sessionCookie')
export class PingController extends Controller {
  @Validate()
  @OperationId('Ping session keepalive.')
  @Put('')
  @SuccessResponse('200', 'Ping processed')
  @Example({ status: 200, response: 'OK', message: '', data: null })
  public async ping(@Request() request: ExpressRequest): Promise<ResponseBuilder> {
    return ResponseBuilder.buildResponse().status(200);
  }
}
```

### 3) Ensure controller is included in TSOA scan
Verify `controllerPathGlobs` in `tsoa.json` includes the controller file.
If a controller is not included there, it will not be present in `openapi.json`.

### 4) Generate OpenAPI spec
Run:

```
npm run openapi:tsoa:spec
```

This command runs `tsoa spec` and then injects `docs/openapi/INTRODUCTION.md` into `info.description` of `docs/openapi/openapi.json`.

### 5) Build static HTML documentation
Run:

```
npm run openapi:redoc:html
```

Or run both steps together:

```
npm run openapi:redoc:build
```

### 6) Optional: generate TSOA routes artifact
Run:

```
npm run openapi:tsoa:routes
```

This generates `docs/openapi/routes/routes.ts`. It is useful as an extra TSOA validation artifact, but it is not required to build `openapi.json` and `openapi.html`.

### 7) Validate project build
Recommended final check:

```
npm run build
```

## Legacy endpoints notes
For legacy documentation:
- Keep documentation controllers under `src/controllers/legacy/*.legacy.controller.ts`.
- Reuse real legacy request/response and error shapes.
- Keep tags consistent with project domains (`user`, `customer`, `firewall`, `cluster`, `fwcloud`, etc.).

## Tags and grouping
Tags and visual grouping for docs are configured in `tsoa.json` (`spec.spec.tags` and `x-tagGroups`).
Keep names stable and consistent across modern and legacy endpoints.

## Common mistakes
- Documenting an action that is not connected to a real route.
- Duplicating path segments with `@Route(...)` and method path.
- Forgetting to include controller in `controllerPathGlobs`.
- Treating old `openapi.json` examples as source of truth instead of current code behavior.

## CI note
The OpenAPI docs workflows build docs with `npm run openapi:redoc:build`.
This means spec + ReDoc HTML generation is the required publication path.
