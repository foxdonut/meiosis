# Meiosis-Router V2 Changes

Main changes are that Meiosis-Router now supports nested routes, and listeners for events of
entering, changing, and exiting a route.

Meiosis-Router is also now suitable for standalone use, i.e. even if not using Meiosis for
state management.

## Docs

- Changed default port from 5000 to 5542
- Removed `reload`

## Page

- Router page can now be an array

## Route

- `Route` now has a `top` property
- `Route` now has a `subroute` property

## Router

- `Router` now has a `listen` method with `enter`, `change`, and `exit` callbacks
- `Router` now has an `unlisten` method
- `Router` now uses `navigate` method to notify listeners
- `Router.toUrl` method now accepts an array

## RouteConfig

- `RouteConfig` value can now be an array for child routes

## Examples

- History mode server now uses `express` instead of `paperplane`
