# Emitly · Socket Box frontend

A React interface for a shared checkbox grid. It uses Vite, Socket.IO, and virtualized rendering.

## Preview

[![Emitly sign-in screen with the Aura Auth button](screenshots/preview.jpg)](screenshots/preview.jpg)

The screenshot shows the sign-in screen. Authentication and live checkbox updates require the corresponding services.

## Run locally

Install dependencies with `pnpm install` and run `pnpm dev`. Configure `VITE_API_URL`, `VITE_AURA_AUTH_URL`, `VITE_CLIENT_ID`, and `VITE_REDIRECT_URI` for your development setup.

The [Socket Box server](https://github.com/Satpal777/socket-box) supplies the grid and real-time events. Use `pnpm build` to create a production bundle.

Browser configuration is public. Keep confidential OAuth credentials on the server.
