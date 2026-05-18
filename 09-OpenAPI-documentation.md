# OpenAPI documentation with TSOA

This page documents the full process used in FWCloud-API to maintain OpenAPI documentation.

It follows the project architecture described in the wiki:
- Routing: `03---Routing`
- Controllers: `04---Controllers`
- API call documentation: `06---API-Call-Documentation`

## Goal
Generate accurate OpenAPI docs from real runtime behavior, without introducing fake endpoints or changing business logic.

Generated artifacts:
- `docs/openapi/openapi.json`
- `docs/openapi/openapi.html`

## Inputs and outputs
Primary inputs:
- Modern routing: `src/routes/routes.ts`
- Legacy routing: `src/routes/**.js`
- Modern controllers: `src/controllers/**`
- Legacy documentation controllers: `src/controllers/legacy/*.legacy.controller.ts`
- TSOA config: `tsoa.json`

Primary outputs:
- OpenAPI spec: `docs/openapi/openapi.json`
- ReDoc HTML: `docs/openapi/openapi.html`
- Optional generated routes artifact: `docs/openapi/routes/routes.ts`

## Scripts

```
npm run openapi:tsoa:spec
npm run openapi:redoc:html
npm run openapi:redoc:build
npm run openapi:tsoa:routes
npm run build
```

What each script does:
- `openapi:tsoa:spec`: runs `tsoa spec` and injects `docs/openapi/INTRODUCTION.md` into `info.description`.
- `openapi:redoc:html`: builds static HTML from `openapi.json`.
- `openapi:redoc:build`: runs spec + HTML generation.
- `openapi:tsoa:routes`: generates `docs/openapi/routes/routes.ts` (useful extra validation, not required for HTML publishing).

## Decision matrix: legacy vs non-legacy
Use this rule first:
- If endpoint is defined in `src/routes/routes.ts` and handled by a TypeScript controller in `src/controllers/**`, treat it as non-legacy.
- If endpoint is defined in `src/routes/**.js`, treat it as legacy and document it in `src/controllers/legacy/*.legacy.controller.ts`.

Do not mix both flows for the same endpoint.

## Unified baseline workflow
1. Locate the real runtime endpoint first.
2. Map route -> controller class -> method.
3. Document in the correct controller type (non-legacy or legacy).
4. Verify controller is included by `controllerPathGlobs` in `tsoa.json`.
5. Regenerate OpenAPI artifacts.
6. Validate result in `openapi.json`, `openapi.html`, and project build.

## Non-legacy flow (detailed)
This section applies to endpoints handled by modern TypeScript controllers.

### 1) Locate route in `src/routes/routes.ts`
Find the exact route statement and resolve full path from prefixes.

Example in this repo:

```ts
router.prefix('/ping', (router: RouterParser) => {
  router.put('/', PingController, 'ping').name('ping.pong');
});
```

Resolved endpoint:
- Method: `PUT`
- Path: `/ping`
- Controller action: `PingController.ping`

### 2) Locate and document the real controller method
Open the real controller and add or verify TSOA decorators there.
Do not create a separate documentation-only controller for non-legacy endpoints.

### 3) Keep runtime validation conventions
According to project controller conventions, action methods should use `@Validate()` (or `@Validate(DTO)` / `@ValidateQuery(DTO)` where applicable).
TSOA decorators document behavior; runtime validation decorators enforce request validation.

### 4) Add complete TSOA metadata
Typical non-legacy method needs:
- Class decorators: `@Route`, `@Tags`, usually `@Security('sessionCookie')`
- Method decorators: `@OperationId`, HTTP decorator, `@SuccessResponse`, `@Response`, `@Example`
- Parameter decorators where needed: `@Path`, `@Query`, `@Body`, `@Request`

### 5) Non-legacy illustrative example (real repo endpoint)
Route source (`src/routes/routes.ts`):

```ts
router.prefix('/ping', (router: RouterParser) => {
  router.put('/', PingController, 'ping').name('ping.pong');
});
```

Controller documentation (`src/controllers/ping/ping.controller.ts`):

```ts
@Route('ping')
@Tags('ping')
@Security('sessionCookie')
export class PingController extends Controller {
  @Validate()
  @OperationId('Ping session keepalive.')
  @Put('')
  @SuccessResponse('200', 'Ping processed')
  @Example<PingApiEnvelopeResponse>({
    status: 200,
    response: 'OK',
    message: '',
    data: null,
  })
  @Response<{ message: string }>('default', 'Unexpected error')
  public async ping(@Request() request: ExpressRequest): Promise<ResponseBuilder> {
    return ResponseBuilder.buildResponse().status(200);
  }
}
```

Why this is correct:
- Route path `/ping` maps cleanly to `@Route('ping') + @Put('')`.
- Method and controller match runtime route mapping.
- Security and responses are explicit.
- Example payload improves generated docs readability.

### 6) Register non-legacy controller in `tsoa.json`
If you document a non-legacy controller not currently scanned by TSOA, add it to `controllerPathGlobs`.
If it is not scanned, it will not appear in `openapi.json`.

### 7) Keep tags and grouping consistent
If you add a new functional area, update:
- `spec.spec.tags`
- `x-tagGroups`

in `tsoa.json`, so docs navigation remains clean.

### 8) Validate non-legacy docs
Run:

```
npm run openapi:tsoa:spec
npm run openapi:redoc:html
npm run openapi:tsoa:routes
npm run build
```

Then verify:
- path exists with expected method
- operationId is readable
- request/response schemas and examples are correct
- security requirements are correct

## Legacy flow (detailed)
This section applies to endpoints defined in `src/routes/**.js`.

### 1) Identify the legacy family controller
If you create a new family, add `src/controllers/legacy/<name>-legacy.controller.ts` and keep class name pattern `<Name>LegacyController`.

### 2) Extract real endpoint contract from legacy route code
From `src/routes/**.js`, capture:
- method and path (`router.get/post/put/delete`)
- request fields (`req.body`, `req.params`, `req.query`)
- status codes used in `res.status(...)`
- success payload shape
- error payload shape (`fwcErr`, `msg`, restrictions)
- access behavior (session, restricted middleware, admin-only behavior, etc.)

Use route JSDoc `@apiParam`, `@apiSuccessExample`, `@apiErrorExample` as primary source for examples.

### 3) Build the legacy controller file in consistent order
Recommended order:
1. TSOA imports
2. Local request/response/error interfaces
3. Class decorators (`@Route`, `@Tags`, `@Security`)
4. Methods in similar order to route file

### 3.1) Legacy controller construction example
Example goal: document these legacy routes from `src/routes/user/customer.js`:
- `PUT /customer/get`
- `PUT /customer/restricted`

Example `src/controllers/legacy/customer-legacy.controller.ts` skeleton:

```ts
import { Body, Example, Put, Response, Route, Security, SuccessResponse, Tags } from 'tsoa';

interface LegacyCustomerErrorResponse {
  fwcErr?: number;
  msg?: string;
}

interface LegacyCustomerRequest {
  customer: number;
}

interface LegacyCustomerResponse {
  id: number;
  name: string;
  addr: string;
  phone: string;
  email: string;
  web: string;
  created_at: string;
  updated_at: string;
  created_by: number;
  updated_by: number;
}

interface LegacyCustomerRestrictionResponse {
  result: boolean;
  restrictions: Record<string, boolean>;
}

@Route('customer')
@Tags('customer')
@Security('sessionCookie')
export class CustomerLegacyController {
  /**
   * Get customer data.
   * @summary Get customer data.
   * @example requestBody { "customer": 2 }
   */
  @Put('get')
  @SuccessResponse('200', 'Get customer data')
  @Example<LegacyCustomerResponse>({
    id: 2,
    name: 'FWCloud.net',
    addr: 'C/Carrasca, 7 - 03590 Altea (Alicante) - Spain',
    phone: '+34 966 446 046',
    email: 'info@fwcloud.net',
    web: 'https://fwcloud.net',
    created_at: '2019-05-13T10:40:36.000Z',
    updated_at: '2019-05-13T10:40:36.000Z',
    created_by: 0,
    updated_by: 0,
  })
  @Response<LegacyCustomerErrorResponse>(400, 'Legacy endpoint error', {
    fwcErr: 1002,
    msg: 'Not found',
  })
  public async get(@Body() requestBody?: LegacyCustomerRequest): Promise<LegacyCustomerResponse> {
    return {
      id: 2,
      name: 'FWCloud.net',
      addr: 'C/Carrasca, 7 - 03590 Altea (Alicante) - Spain',
      phone: '+34 966 446 046',
      email: 'info@fwcloud.net',
      web: 'https://fwcloud.net',
      created_at: '2019-05-13T10:40:36.000Z',
      updated_at: '2019-05-13T10:40:36.000Z',
      created_by: 0,
      updated_by: 0,
    };
  }

  /**
   * Check that there are no restrictions for customer deletion.
   * @summary Restrictions for customer deletion.
   * @example requestBody { "customer": 10 }
   */
  @Put('restricted')
  @SuccessResponse('204', 'No deletion restrictions')
  @Response<LegacyCustomerRestrictionResponse>(403, 'Legacy endpoint restriction', {
    result: true,
    restrictions: {
      CustomerHasUsers: true,
    },
  })
  public async restricted(@Body() requestBody?: LegacyCustomerRequest): Promise<void> {
    return;
  }
}
```

What this example illustrates:
- how to map `router.put('/get')` and `router.put('/restricted')` to TSOA decorators
- how to model legacy error envelopes (`fwcErr`, `msg`)
- how to represent restriction responses (`403`) and no-content success (`204`)
- how to keep legacy documentation controllers side-effect free

### 4) Map router definitions to decorators exactly
- `router.post('/login', ...)` -> `@Post('login')`
- `router.post('', ...)` or `router.post('/', ...)` -> `@Post('/')`
- `router.put('/get', ...)` -> `@Put('get')`
- `router.get('/all/get', ...)` -> `@Get('all/get')`

Avoid duplicated segments between `@Route(...)` and method path.

### 5) Apply security decorators carefully
Default legacy pattern used in repo:
- class level: `@Security('sessionCookie')`
- unauthenticated login endpoints: `@NoSecurity()`
- mutating operations requiring confirmation token:
  - `@Security({ sessionCookie: [], confirmToken: [] })`

Match runtime behavior, not assumptions.

### 6) Type legacy request/response contracts explicitly
Conventions already used in legacy controllers:
- `LegacyXRequest` per action payload
- `LegacyXResponse` for success payloads
- `LegacyXErrorResponse` with `fwcErr` and `msg`
- `Promise<void>` for `204` endpoints
- union response types when endpoint has multiple valid success shapes

### 7) Document success and error variants per method
Each method should include:
- `@SuccessResponse(...)`
- at least one `@Example<...>(...)` for success payload
- `@Response<...>(status, ...)` for known errors/restrictions

Typical legacy patterns in this repo:
- `400` with `{ fwcErr, msg }`
- `401` login errors
- `403` restriction responses
- `204` no-content success

### 8) Keep legacy controllers documentation-only
Controllers under `src/controllers/legacy` are OpenAPI documentation artifacts.
They should not execute runtime business logic, DB access, or side effects.

### 9) Validate legacy additions
Run:

```
npm run openapi:tsoa:spec
npm run openapi:redoc:html
npm run openapi:tsoa:routes
npm run build
```

Verify:
- endpoint path/method exists
- security is correct
- examples match legacy behavior
- tags are consistent

## Final verification checklist
- Endpoint exists in runtime routing code.
- Correct flow used (legacy vs non-legacy).
- Decorators map exactly to route behavior.
- Controller is included in `controllerPathGlobs`.
- `openapi.json` and `openapi.html` regenerated.
- Build passes.

## Common mistakes
- Documenting endpoint in wrong flow (legacy vs non-legacy).
- Duplicating path prefixes between class and method decorators.
- Forgetting to update `controllerPathGlobs` for new documented controllers.
- Missing `@NoSecurity()` for login-like legacy endpoints.
- Missing confirm-token override for mutating operations.
- Using examples that do not match actual runtime payload shapes.
