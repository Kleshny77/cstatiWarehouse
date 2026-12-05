# CSTATI Digital Warehouse

[Русский](README.md) · **English**

An iOS app for event organizers whose shared equipment is stored by different team members. It shows what the team has, who holds it, and which items are already reserved for an event.

Individual third-year course project at the HSE University Faculty of Computer Science, built for the CSTATI student organization.

## How the team uses the warehouse

1. **Track inventory.** An item card shows its custodian, storage location, quantity, category, and expiration date. Changes appear in the activity history.
2. **Reserve items for an event.** Create an event, reserve the quantities you need, and check remaining stock.
3. **Plan pickups.** The app gathers custodians' addresses, orders the stops, and plots the route on a map.
4. **Monitor stock.** The dashboard shows inventory status and items nearing expiration. Members can discuss items and configure notifications.

An organizer invites members with a code and manages their roles within the organization.

## Project architecture

| Component | Implementation |
|---|---|
| [iOS client](ios/cstatiWarehouse) | SwiftUI, VIPER for scenes, and a Coordinator for navigation. MapKit handles routes and Charts powers the dashboard. |
| [Client services](ios/cstatiWarehouse/Services) | REST, WebSocket, caching, and a change queue for offline use. |
| [Go API](backend) | Use cases are separated from HTTP, storage, and other external integrations. |
| [PostgreSQL](backend/migrations) | Stores organizations, members, items, events, reservations, and history. Goose migrations version the schema. |
| [CI](.github/workflows/ci.yml) | Go checks, PostgreSQL integration tests, and iOS simulator tests. |

## Run locally

You need Docker with Compose and Xcode with an iOS 26.1 or later simulator.

```bash
cd backend
cp .env.example .env
```

Set your own `JWT_SECRET` of at least 32 characters in `.env`. Then start the server and PostgreSQL. The server applies the migrations on startup.

```bash
PUBLIC_BASE_URL=http://127.0.0.1:8080 docker compose up -d --build
curl -fsS http://127.0.0.1:8080/healthz
```

A response of `{"status":"ok"}` confirms that the server is responding. Open the [Xcode project](ios/cstatiWarehouse.xcodeproj), choose the **cstatiWarehouse** scheme, then set `BACKEND_URL=http://127.0.0.1:8080` under **Edit Scheme → Run → Arguments → Environment Variables**. Run the app in the simulator, then create a test organization and inventory items. Email registration is sufficient for this scenario. When testing on an iPhone, set both URLs to a server address the phone can reach.

### Sample warehouse inventory

After running the migrations, run these commands from `backend` with the address of an existing local account. `seed-warehouse` creates items in that account's personal warehouse. `seed-cstati-party` requires the account to belong to the shared organization named `cstati`.

```bash
SEED_USER_EMAIL='dev@example.test' make seed-warehouse
SEED_USER_EMAIL='dev@example.test' make seed-cstati-party
```

## Tests

From the `backend` directory, run `make test` for the Go tests. The `make test-integration` command requires a running PostgreSQL instance from the local setup. In Xcode, **Product → Test** runs the [unit tests](ios/cstatiWarehouseTests) and [UI tests](ios/cstatiWarehouseUITests).
