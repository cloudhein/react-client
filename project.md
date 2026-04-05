# React Client - FlexTrack Debt Tracker

## Project Overview

FlexTrack is a debt tracking platform consisting of a React frontend and multiple Go backend services. The frontend is a Create React App with React Router v6, Axios for HTTP requests, and WebSocket support for real-time notifications.

## Environment Configuration

Found in `.env.production.local`:

```
REACT_APP_API_URL=https://api.nandaxsr.xyz
REACT_APP_API_PORT=443
```

Combined endpoint: `https://api.nandaxsr.xyz:443`

However, note that port 443 is the default HTTPS port, so effectively the base URL resolves to: `https://api.nandaxsr.xyz`

## Configuration Flow

1. **src/config.js** - Central configuration:
   - Reads `REACT_APP_API_URL` (default: `http://localhost`)
   - Reads `REACT_APP_API_PORT` (default: `8080`)
   - Constructs `BASE_URL = "${URL}:${PORT}"`

2. **src/axiosSetup.js** - Axios HTTP client configuration:
   - Creates axios instance with `baseURL: BASE_URL`
   - Response interceptor handles 401 errors by clearing auth and redirecting to login

3. **src/contexts/AuthContext.js** - Authentication context:
   - Creates separate axios instance with same `BASE_URL`
   - Response interceptor handles 403 errors
   - Login API call: `POST ${BASE_URL}/expenses/v1/auth/login`

## API Endpoints Used

### HTTP REST API (via Axios):
- `POST /expenses/v1/auth/login` - User authentication
- `GET /expenses/v1/users` - Fetch all users/lenders
- `GET /expenses/v1/debts` - Fetch debts (borrower view)
- `POST /expenses/v1/debts` - Create new debt
- `GET /expenses/v1/debts/lender` - Fetch debts (lender view)
- `DELETE /expenses/v1/debts/:id` - Delete debt (with optimistic concurrency using `X-Expected-Version` header)
- `GET /expenses/v1/transactions?debt_id=:id` - Fetch transactions for a debt
- `POST /expenses/v1/transactions` - Create new transaction

### WebSocket (real-time notifications):
- `ws://${BASE_URL}/notifier/v1/notifications/subscribe`

## Application Structure

### Routes:
- `/` - HomePage (protected/unprotected based on auth state)
- `/debts` - DebtsPage (protected) - borrower view of debts
- `/debts/lender` - LenderDebtsPage (protected) - lender view with drag-to-delete
- `/transactions/:debtId` - TransactionsPage (protected) - transaction history
- `/notifications` - NotificationsPage (protected) - real-time WebSocket notifications
- `/login` - LoginPage (unprotected)

### Key Components:
- `AuthProvider` - Manages auth state (token, user) in React Context
- `AuthRoute` - Route guard that redirects unauthenticated users to login
- `useAuth` - Custom hook for token retrieval with automatic redirect
- `AddDebtModal` - Modal form for creating debts
- `AddTransactionModal` - Modal form for creating transactions

### Features:
- JWT-based authentication stored in localStorage
- Protected routes with token-based authorization
- Real-time notifications via WebSocket
- Drag-and-drop debt deletion (lender view)
- Form validation and error handling
- Responsive design with Tailwind CSS
- Lottie animations for empty states

## Security Notes

- Authentication tokens stored in localStorage (XSS vulnerability - should consider httpOnly cookies)
- WebSocket uses ws:// for production (should be wss:// for secure connections)
- No CSRF protection observed
- Authorization: Bearer token pattern implemented

## Technology Stack

- React 18.3.1
- React Router DOM 6.25.1
- Axios 1.7.2
- Tailwind CSS 3.4.6
- Lottie React 2.4.0
- date-fns 3.6.0

## Development Guidelines

1. **Component Design**: Keep components small and focused
2. **Styling**: Use Tailwind utility classes; avoid custom CSS when possible
3. **State**: Lift state up only as needed; use Context for global state
4. **API Calls**: Use the configured `api` instance from `axiosSetup.js`
5. **Routing**: Add new routes in `App.js` following existing patterns
6. **Authentication**: Wrap protected pages with `AuthRoute` component
7. **Environment**: Use `.env.local` for development overrides (never commit secrets)

## Integration with Backend

The React client is one component of the larger FlexTrack microservices architecture:

- **Primary Backend**: Expenses Service (Go)
- **Authentication**: JWT from Expenses Service
- **Real-time**: WebSocket via Reverse Proxy → Notifier Service
- **Data**: All data operations through Expenses Service REST API

See the main project README.md for full system architecture and microservices details.

## Notes

The application follows a clean, modular architecture with proper separation of concerns, making it maintainable and extensible.

```
