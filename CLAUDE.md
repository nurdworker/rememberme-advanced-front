# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

"Remember Me" is a serverless vocabulary memorization SPA. The frontend lives entirely under `front/` and communicates with an AWS Lambda + API Gateway backend (separate repo). The backend API base URL is configured via environment variable.

## Commands

All commands run from the `front/` directory:

```bash
cd front

npm install          # install dependencies
npm start            # dev server on port 7001 (uses .env.development)
npm run build        # production build (uses .env.production)
npm test             # run Jest tests
npm test -- --testPathPattern=<file>  # run a single test file
```

## Environment Variables

Two `.env` files control which backend is used — both set `REACT_APP_API_GATEWAY_ENDPOINT` and `REACT_APP_ENV`:

- `.env.development` → `localhost:3000`, `REACT_APP_ENV=dev`
- `.env.production` → `https://api.rememberme.nurd.work`, `REACT_APP_ENV=prod`

`isDev` (`process.env.REACT_APP_ENV === "dev"`) gates the `<TestZone />` component rendered in the app.

## Architecture

### State Management (`store.ts`)
Uses a single hand-rolled Redux reducer — no `createSlice`. All actions are plain string types (`SET_DATA_LISTS`, `SET_LOADING`, etc.). The `ReduxState` shape has three top-level keys: `mode` (UI flags), `userInfo`, and `data` (lists + words).

### Authentication (`auth.ts`)
`auth` is an object with two roles:
1. **OAuth helpers** — implements PKCE flow: `createCodeVerifier` → `createCodeChallenge` → `joinGoogleOauthUrl` redirects to Google; after redirect, `sign()` exchanges the code for tokens stored in `localStorage`.
2. **`auth.api`** — an Axios instance with two interceptors:
   - *Request*: injects `Access-Token` and `email` query param from `localStorage`; rejects immediately with `"need sign"` if no auth data present.
   - *Response*: handles HTTP 419 by retrying the original request with the `Refresh-Token` header; clears `localStorage` and reloads on unrecoverable auth errors.

All authenticated API calls must use `auth.api`, not plain `axios`.

### API Calls (`funcs.ts`)
`useFuncs()` is a custom hook that returns all shared async operations (`fetchListsData`, `fetchWordsData`, `sendApiToEditWords`, `sendApiToEditLists`) and UI helpers (`showAlert`, `checkWordDataLength`, `checkListDataLength`). It uses refs (`isFetchingWordsProcessing`, `isFetchingListsProcessing`) as mutex flags to prevent concurrent duplicate fetches.

### Deferred Write Queue (`QueueContext.tsx` + `staticData.ts`)
Edits to lists and words are not sent immediately. Instead they are enqueued into two `Queue<T>` instances (one for lists, one for words). The queue auto-flushes via `_trigger()` when it reaches `maxSize`. Flush also happens:
- On `beforeunload`
- On route change (mobile only)
- Explicitly before fetching fresh list data (`processQueueThenFetch` in `App.tsx`)

The `Queue` class deduplicates by `_id` — enqueueing an item with an existing `_id` replaces the old entry.

### Routing (`App.tsx`)
| Path | Component |
|------|-----------|
| `/` | `Home` |
| `/wordlists` | `Lists` |
| `/incorrectlists` | `IncorrectLists` |
| `/lists/:id` | `Words` |
| `/auth` | `Auth` (OAuth callback handler) |
| `/tests` | `Tests` |

### Component Structure
- `src/components/` — page-level components (`Lists`, `Words`, `Tests`, `IncorrectLists`, `Home`, `Auth`)
- `src/components/small/` — reusable UI components (`ListBox`, `WordBox`, `IncorrectListBox`, `AlertModal`, `ConfirmAlertModal`, `CreateListModal`, `CreateWordModal`, `Loading`, `BlockLoading`)
- `src/components/test/` — test-only components
- `src/staticData.ts` — static config, utility functions (`updateListInArray`, `updatedWordsArray`), data validators (`checkFormFuncs`), and the `Queue` class

### Key Types (`src/types/index.ts`)
Core domain types: `List`, `Word`, `IncorrectList`, `TestingData`, `TestResult`. `FilteredWord` and `FilteredList` strip server-only fields (`user_id`, `creation_date`) before sending edit requests.

## List Ordering
List order is persisted in `localStorage` under the key `reorderedLists` (an array of `_id` strings). On fetch, the saved order is applied before merging newly created lists that aren't yet in the saved order.
