# frontend

A simple web frontend. Part of the gRPC practice project.

This is a static HTML/JS page that talks to `api-gateway` over HTTP/REST. It has no knowledge of gRPC or Protobuf — that complexity lives in the gateway.

## Architecture

```
browser → HTTP → api-gateway → gRPC → greeter-service
```

## Structure

```
frontend/
├── src/
│   ├── index.html          # Main page
│   ├── style.css           # Styles
│   └── app.js              # Fetch calls to api-gateway
└── .github/
    └── workflows/
        └── deploy.yml      # CI/CD: deploy to Cloudflare Pages or Vercel
```

## Running locally

Open `src/index.html` in a browser, or serve it with any static file server:

```bash
npx serve src
```

By default, API calls point to `http://localhost:8080`. Update `app.js` to point to the deployed gateway URL in production.

## Deployment

Deployed as static content to Cloudflare Pages or Vercel. GitHub Actions triggers on push to `main` and runs the deploy command.
