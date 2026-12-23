# Map4D Route Explorer

Build a directions request from an origin, a destination and a travel mode. The React interface shows the request URL alongside the formatted API response, making it easy to compare two trips.

```mermaid
flowchart LR
    A[Route inputs] --> B[Redux state]
    B --> C[Map4D route request]
    C --> D[JSON response]
```

## Run locally

From the repository root, run

```bash
npm install
npm run serve
```

Open `http://localhost:3110`. Supply a valid Map4D key for live requests. Select two locations and change the vehicle type to compare routes. The request URL can include the key, so remove it before sharing a screenshot.

## Follow a request

- [The result panel](src/components/demo/result/result.js) builds the parameters and renders the response.
- [routeApi.js](src/api/routeApi.js) sends a GET request to `/route`.
- [apiClient.js](src/api/apiClient.js) sets the Map4D development endpoint. Check that endpoint if requests fail.

Run `npm run build` for the production bundle.
