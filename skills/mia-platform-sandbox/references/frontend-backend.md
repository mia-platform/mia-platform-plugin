# Frontend → backend calls in the Mia-Platform preview

Every service of a project is served same-origin under `/api/preview/<project>/<service_path>/proxy/...`, e.g.
`/api/preview/<project>/services/backend/proxy/api/items`. The frontend page lives under the same project prefix. This is the
only way calls work in the preview.

## 1. One helper: `api(path, init)`

Every frontend starter except react-native ships it: react-vite / vue-vite `src/lib/api.ts`, nextjs `lib/api.js` (client
components only), angular `src/app/api.ts`, static `api.js` (loaded before `script.js`). Open it, set `BACKEND_SERVICE` to the
backend's service path exactly (e.g. `services/backend`), and call `api('api/items')`, or `apiUrl('api/items')` where you need a
URL string (`<img src>`, `EventSource`, WebSocket, an axios `baseURL`, a form action).

The backend serves its routes under `/api/...` (Express `app.get('/api/items')`, Spring `@RequestMapping("/api/items")`,
FastAPI `@app.get('/api/items')`), and the frontend calls the same path through the helper. For any other frontend, add:

```ts
export const BACKEND_SERVICE = 'services/backend' // the service_path vfs_switch_service returned
export function apiUrl(path: string): string {
  const clean = path.replace(/^\/+/, '')
  const root = /^(\/api\/preview\/[^/]+)\/(?:[^/]+\/)+proxy\//.exec(window.location.pathname)?.[1]
  return root ? `${root}/${BACKEND_SERVICE}/proxy/${clean}` : clean
}
export const api = (path: string, init: RequestInit = {}) => fetch(apiUrl(path), init)
```

## 2. Never write in the frontend

`fetch('/api/...')` (root-absolute: escapes the proxy prefix and 404s), `http://localhost:<port>`, a preview URL, a project or
session id, a custom header, a Vite `server.proxy`, or CORS configuration.

## 3. Start order: backend first

`vfs_switch_service` to the backend, `vfs_get_preview_url` and wait until ready; then the frontend. An idle preview stops after
30 minutes: if API calls later fail with 404 / "Preview not found", run `vfs_get_preview_url` for the backend again.

## 4. When a call fails, diagnose

A 404 with an HTML status page: the backend preview is not running (step 3). A 404 JSON from the app: the path is wrong, compare
with the backend routes. A 500: read the backend's `vfs_preview_status (view: logs)`. The proxy routing works; never replace it with a
hard-coded URL.

## 5. Routers need the prefix as their base

A React app with `react-router-dom` must set `<BrowserRouter basename>` to the preview prefix, or every route fails to match and
the page is blank:

```tsx
function detectBasename(): string {
  const match = window.location.pathname.match(/^\/api\/preview\/(?:[^/]+\/)+?proxy(?=\/|$)/)
  return match ? match[0] : '/'
}
<BrowserRouter basename={detectBasename()}>...</BrowserRouter>
```

The same applies to Vue Router's `base` and Angular's `APP_BASE_HREF`.

## 6. Backend to backend

Server-side: read the sibling's URL from its environment variable (`<SERVICE>_URL`, e.g. `BACKEND_URL`), never a port.
A service inside a compose app is `<STACK>_<SERVICE>_URL` (`services/stack` + `crud-service` = `STACK_CRUD_SERVICE_URL`),
never the stack's preview URL.
