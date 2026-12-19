# Boardly: Project Spec 2027

Dec 20, 2026 · @Abdul Basit Bhat

## Product overview

Boardly is a collaborative task board in the style of Trello. Users create workspaces, invite members, and organise work on boards made of lists and cards. Cards carry descriptions, labels, due dates, checklists, comments and attachments. Changes made by one member appear instantly for everyone viewing the same board.

**Core flow:** sign up → create a workspace → invite members → create a board → add lists → add and move cards → collaborate on card details in real time.

**Roles**

| Role | Scope | Can |
| --- | --- | --- |
| Workspace owner | Workspace | Everything, including deleting the workspace and managing members |
| Workspace admin | Workspace | Manage boards and members; cannot delete the workspace |
| Member | Workspace | Create boards; edit boards they belong to |
| Board viewer | Board | Read a board; cannot change it |

**Out of scope:** payments, public boards, third-party integrations, mobile apps, email inboxes, automation rules.

## Tech stack

| Area | Choice |
| --- | --- |
| Language and runtime | C# on .NET 10 |
| API | ASP.NET Core: Minimal APIs, plus one controller-based area for reference |
| Structure | Vertical slices (feature folders) |
| Data access | EF Core with migrations; Dapper for one reporting query |
| Database | PostgreSQL (Docker locally) |
| Validation | FluentValidation |
| Mapping | Hand-written mapping extension methods (no AutoMapper) |
| Auth | ASP.NET Core Identity, JWT access tokens with refresh tokens |
| Logging and telemetry | Serilog, OpenTelemetry |
| Caching | HybridCache; Redis in production |
| Real-time | SignalR, Redis backplane in production |
| Backend tests | xUnit, NSubstitute, WebApplicationFactory, Testcontainers |
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS v4 |
| Server state | TanStack Query (plus plain `fetch` examples for reference) |
| Client state | Zustand |
| Forms and validation | React Hook Form, Zod |
| Routing | React Router |
| Drag and drop | dnd-kit |
| Frontend tests | Vitest, React Testing Library |
| Infrastructure | Docker, Docker Compose, GitHub Actions, a cloud host |

**Repository layout**

```text
boardly/
  backend/
    src/Boardly.Api/
      Features/            # one folder per feature: Boards, Lists, Cards, ...
      Common/              # errors, auth, mapping, validation, extensions
      Data/                # DbContext, entity configurations, migrations
    tests/Boardly.Tests/
    playground/            # standalone C# syntax demos
  frontend/
    src/
      features/            # boards, cards, auth, workspaces, ...
      components/ui/       # design-system components
      lib/                 # api client, query client, utils
      stores/              # Zustand stores
    playground/            # standalone TS and React demos
  docs/
    CONCEPTS.md            # concept → file index
    demo-days/             # one write-up per closed epic
  docker-compose.yml
```

## Domain model

*Diagram: Everything hangs off workspace, board, list, card (Boardly entities · the workspace → board → list → card spine)*

The highlighted spine carries the product; users join workspaces and boards through member tables, and labels link to cards many-to-many.

| Entity | Key fields | Relationships |
| --- | --- | --- |
| User | Id, Email, DisplayName, AvatarUrl, CreatedAt | Belongs to many workspaces through WorkspaceMember |
| Workspace | Id, Name, Slug, OwnerId, CreatedAt | Has many members and boards |
| WorkspaceMember | WorkspaceId, UserId, Role (Owner, Admin, Member), JoinedAt | Joins users and workspaces |
| Invitation | Id, WorkspaceId, Email, Role, Token, ExpiresAt, AcceptedAt | Belongs to a workspace |
| Board | Id, WorkspaceId, Title, Description, Background, IsArchived, CreatedAt | Has many lists, labels and board members |
| BoardMember | BoardId, UserId, Role (Editor, Viewer) | Joins users and boards |
| List | Id, BoardId, Title, Position, IsArchived | Has many cards |
| Card | Id, ListId, Title, Description, Position, DueDate, IsCompleted, IsArchived, CreatedById, RowVersion | Has labels, assignees, checklists, comments, attachments |
| Label | Id, BoardId, Name, Color | Many-to-many with cards |
| CardAssignee | CardId, UserId | Joins users and cards |
| Checklist | Id, CardId, Title, Position | Has many checklist items |
| ChecklistItem | Id, ChecklistId, Text, IsDone, Position | Belongs to a checklist |
| Comment | Id, CardId, AuthorId, Body, CreatedAt, EditedAt | Belongs to a card and a user |
| Attachment | Id, CardId, FileName, ContentType, SizeBytes, StorageKey, UploadedById | Belongs to a card |
| Activity | Id, BoardId, CardId, ActorId, Type, Data (JSON), CreatedAt | Audit trail for a board |
| Notification | Id, UserId, Type, Data (JSON), IsRead, CreatedAt | Belongs to a user |

**Business rules**

1. **Ordering.** Lists and cards are ordered by a `Position` value using fractional indexing: a moved item gets a position between its new neighbours, so a move updates one row instead of renumbering the list.
2. **Soft delete.** Boards, lists and cards are archived, not deleted, and can be restored. Archived items are excluded from queries by a global filter.
3. **Access.** Only workspace members can see its boards. Board viewers can read but not change anything. Only owners and admins can manage members or delete boards.
4. **Concurrency.** Cards carry a `RowVersion`. Saving a card that changed since it was loaded is rejected with 409 Conflict.
5. **Activity.** Every create, move, update, archive and comment writes an Activity record.
6. **Limits.** Attachments are at most 10 MB; a board has at most 50 lists; a list has at most 500 cards.

## Designs

**Screens**

| Screen | Route | Contents |
| --- | --- | --- |
| Sign in / Sign up | `/login`, `/register` | Email and password forms, link between the two |
| Workspace home | `/w/:slug` | Sidebar of workspaces; grid of board tiles; “Create board” tile |
| Board view | `/b/:boardId` | Board header (title, members, filter, menu); horizontal scroll of lists; cards in each list; “Add list” column |
| Card detail | `/b/:boardId/c/:cardId` (modal over the board) | Title, description, labels, assignees, due date, checklists, attachments, comments, activity |
| Workspace settings | `/w/:slug/settings` | Name, members table with roles, invitations |
| Profile | `/profile` | Name, avatar, password, theme |

**Board view**

*Diagram: Board view: lists scroll sideways, cards stack inside (Board view wireframe)*

**Card detail**

*Diagram: Card detail: content on the left, actions on the right (Card detail modal wireframe)*

**Sign in**

*Diagram: Sign in: one centred card, two fields, one action (Sign in wireframe (sign up adds display name and confirm password))*

**Workspace home**

*Diagram: Workspace home: workspaces on the left, boards as tiles (Workspace home wireframe)*

**Workspace settings**

*Diagram: Workspace settings: members and roles in one table, invite below (Workspace settings wireframe)*

**Design system:** neutral greys with one accent colour (blue), 8px spacing grid, rounded-lg corners, light and dark themes, minimum 44px tap targets, visible focus rings.

## Epic 1: Core API

The complete backend for Boardly, usable from an HTTP client before any UI exists.

### Features

- As a visitor, I can register, sign in, refresh my session and sign out.
- As a user, I can create workspaces, rename them, and see the ones I belong to.
- As an owner or admin, I can invite people by email, change member roles and remove members.
- As a member, I can create, rename, archive and restore boards.
- As an editor, I can create, rename, reorder and archive lists.
- As an editor, I can create cards, edit title, description and due date, move cards within and between lists, and archive them.
- As an editor, I can manage board labels and apply them to cards, and assign members to cards.
- As an editor, I can add checklists and items to a card and tick items off.
- As a member, I can comment on cards and edit or delete my own comments.
- As an editor, I can upload, download and delete card attachments.
- As a member, I can search cards in a workspace by text, label, assignee and due date.
- As a member, I can see a board’s activity history.

### Technical requirements

- Vertical-slice structure: each feature folder holds its endpoints, request and response DTOs, validators and handler logic.
- Minimal APIs grouped with route groups and typed results; the Workspaces feature is also implemented with a controller for comparison.
- EF Core with Fluent API entity configurations, migrations, indexes, owned JSON columns for Activity data, global query filters for archived items, and a `RowVersion` on cards.
- Hand-written mapping extension methods (`ToResponse()`, `ToEntity()`) in each feature.
- FluentValidation for every request DTO, wired through an endpoint filter; validation failures return ProblemDetails.
- Global exception handler mapping domain exceptions to status codes; consistent ProblemDetails for every error.
- ASP.NET Core Identity with JWT access tokens (15 minutes) and rotating refresh tokens; authorization policies for owner, admin, editor and viewer; resource-based checks for board access.
- Options pattern for JWT, storage and limits settings, validated on start.
- Pagination, filtering and sorting on list endpoints, with a shared `PagedResponse<T>`.
- One Dapper query (workspace search or board statistics) alongside EF Core.
- File storage behind an `IFileStorage` interface, implemented on the local disk for now.
- HybridCache for board summaries, invalidated on change; rate limiting on auth endpoints.
- Serilog structured logging with request logging; OpenAPI document with Scalar UI.
- Health check endpoint; PostgreSQL running in Docker Compose.
- `backend/playground`: console files demonstrating each C# Handbook chapter (types, strings, collections, LINQ, records, pattern matching, generics, delegates and events, async).

### API endpoints

All routes are prefixed with `/api/v1`. Every endpoint except registration, sign-in and refresh requires a valid access token. List endpoints accept `page` and `pageSize` (default 20, maximum 100) and return `PagedResponse<T>`.

**Auth**

| Method | Route | Purpose | Success |
| --- | --- | --- | --- |
| POST | `/auth/register` | Create an account | 201 |
| POST | `/auth/login` | Sign in; returns access and refresh tokens | 200 |
| POST | `/auth/refresh` | Exchange a refresh token for new tokens | 200 |
| POST | `/auth/logout` | Revoke the current refresh token | 204 |
| GET | `/me` | Current user’s profile | 200 |
| PUT | `/me` | Update display name and avatar | 200 |
| PUT | `/me/password` | Change password | 204 |

**Workspaces and members**

| Method | Route | Purpose | Success |
| --- | --- | --- | --- |
| GET | `/workspaces` | Workspaces the user belongs to | 200 |
| POST | `/workspaces` | Create a workspace (caller becomes owner) | 201 |
| GET | `/workspaces/{id}` | Workspace details | 200 |
| PUT | `/workspaces/{id}` | Rename (owner or admin) | 200 |
| DELETE | `/workspaces/{id}` | Delete (owner only) | 204 |
| GET | `/workspaces/{id}/members` | List members and roles | 200 |
| PUT | `/workspaces/{id}/members/{userId}` | Change a member’s role | 200 |
| DELETE | `/workspaces/{id}/members/{userId}` | Remove a member | 204 |
| POST | `/workspaces/{id}/invitations` | Invite by email | 201 |
| GET | `/workspaces/{id}/invitations` | Pending invitations | 200 |
| DELETE | `/workspaces/{id}/invitations/{invitationId}` | Cancel an invitation | 204 |
| POST | `/invitations/{token}/accept` | Accept an invitation | 200 |

**Boards and board members**

| Method | Route | Purpose | Success |
| --- | --- | --- | --- |
| GET | `/workspaces/{id}/boards` | Boards in a workspace (filter `archived`) | 200 |
| POST | `/workspaces/{id}/boards` | Create a board | 201 |
| GET | `/boards/{id}` | Board with its lists and cards (summary fields) | 200 |
| PUT | `/boards/{id}` | Update title, description, background | 200 |
| POST | `/boards/{id}/archive` | Archive | 204 |
| POST | `/boards/{id}/restore` | Restore | 204 |
| DELETE | `/boards/{id}` | Delete permanently (owner or admin) | 204 |
| GET | `/boards/{id}/members` | Board members | 200 |
| PUT | `/boards/{id}/members/{userId}` | Add a member or change their role | 200 |
| DELETE | `/boards/{id}/members/{userId}` | Remove a board member | 204 |
| GET | `/boards/{id}/activity` | Paged activity history | 200 |
| GET | `/boards/{id}/stats` | Card counts per list and overdue count (Dapper) | 200 |

**Lists**

| Method | Route | Purpose | Success |
| --- | --- | --- | --- |
| POST | `/boards/{id}/lists` | Create a list | 201 |
| PUT | `/lists/{id}` | Rename | 200 |
| PUT | `/lists/{id}/position` | Reorder (body: `beforeId`, `afterId`) | 200 |
| POST | `/lists/{id}/archive` | Archive | 204 |
| POST | `/lists/{id}/restore` | Restore | 204 |

**Cards**

| Method | Route | Purpose | Success |
| --- | --- | --- | --- |
| POST | `/lists/{id}/cards` | Create a card | 201 |
| GET | `/cards/{id}` | Full card details | 200 |
| PUT | `/cards/{id}` | Update title, description, due date, completion (requires `rowVersion`) | 200 |
| PUT | `/cards/{id}/move` | Move (body: `listId`, `beforeId`, `afterId`) | 200 |
| POST | `/cards/{id}/archive` | Archive | 204 |
| POST | `/cards/{id}/restore` | Restore | 204 |
| PUT | `/cards/{id}/labels/{labelId}` | Apply a label | 204 |
| DELETE | `/cards/{id}/labels/{labelId}` | Remove a label | 204 |
| PUT | `/cards/{id}/assignees/{userId}` | Assign a member | 204 |
| DELETE | `/cards/{id}/assignees/{userId}` | Unassign | 204 |

**Labels**

| Method | Route | Purpose | Success |
| --- | --- | --- | --- |
| GET | `/boards/{id}/labels` | Board labels | 200 |
| POST | `/boards/{id}/labels` | Create a label | 201 |
| PUT | `/labels/{id}` | Rename or recolour | 200 |
| DELETE | `/labels/{id}` | Delete (removes it from all cards) | 204 |

**Checklists**

| Method | Route | Purpose | Success |
| --- | --- | --- | --- |
| POST | `/cards/{id}/checklists` | Add a checklist | 201 |
| PUT | `/checklists/{id}` | Rename | 200 |
| DELETE | `/checklists/{id}` | Delete with its items | 204 |
| POST | `/checklists/{id}/items` | Add an item | 201 |
| PUT | `/checklist-items/{id}` | Edit text or tick | 200 |
| PUT | `/checklist-items/{id}/position` | Reorder | 200 |
| DELETE | `/checklist-items/{id}` | Delete an item | 204 |

**Comments and attachments**

| Method | Route | Purpose | Success |
| --- | --- | --- | --- |
| GET | `/cards/{id}/comments` | Paged comments, newest first | 200 |
| POST | `/cards/{id}/comments` | Add a comment | 201 |
| PUT | `/comments/{id}` | Edit own comment | 200 |
| DELETE | `/comments/{id}` | Delete own comment | 204 |
| POST | `/cards/{id}/attachments` | Upload (multipart form) | 201 |
| GET | `/attachments/{id}` | Download | 200 |
| DELETE | `/attachments/{id}` | Delete | 204 |

**Search, notifications and health**

| Method | Route | Purpose | Success |
| --- | --- | --- | --- |
| GET | `/workspaces/{id}/search` | Search cards: `q`, `labelId`, `assigneeId`, `dueBefore`, `dueAfter` | 200 |
| GET | `/notifications` | Paged notifications, `unreadOnly` filter (Epic 4) | 200 |
| POST | `/notifications/{id}/read` | Mark one as read (Epic 4) | 204 |
| POST | `/notifications/read-all` | Mark all as read (Epic 4) | 204 |
| GET | `/health/live`, `/health/ready` | Health checks (outside `/api/v1`) | 200 |

**Common error responses:** 400 validation failure (ProblemDetails with `errors`), 401 missing or expired token, 403 not allowed, 404 not found or not visible to the user, 409 stale `rowVersion` or duplicate, 413 attachment too large, 429 rate limited.

### Validations

| Field or action | Rule |
| --- | --- |
| Email | Required, valid format, unique per user |
| Password | At least 8 characters, with an uppercase letter, a lowercase letter and a digit |
| Display name | 2 to 50 characters |
| Workspace name | 2 to 60 characters; slug generated, unique |
| Board title | 1 to 100 characters |
| List title | 1 to 60 characters; at most 50 lists per board |
| Card title | 1 to 200 characters; at most 500 cards per list |
| Card description | At most 10,000 characters |
| Due date | Optional; cannot be set more than 5 years ahead |
| Label | Name at most 30 characters; colour from a fixed palette; unique name per board |
| Comment | 1 to 5,000 characters; only the author can edit or delete |
| Attachment | At most 10 MB; allowed types: images, PDF, text, Office documents |
| Invitation | Valid email; not already a member; expires after 7 days |
| Move card | Target list must be on the same board; position must be valid |
| Any write | User must have editor rights on the board; viewers receive 403 |
| Card update | Stale `RowVersion` returns 409 Conflict |

### Acceptance criteria

- [ ] Every feature above works through the `.http` file or Scalar UI.
- [ ] Every endpoint returns the correct status code for success, validation failure, not found, forbidden and conflict.
- [ ] Every error response is ProblemDetails.
- [ ] No endpoint returns an EF entity directly.
- [ ] Moving a card updates only that card’s row.
- [ ] A viewer cannot change anything; a non-member cannot see the board at all.
- [ ] Unit tests cover validators, mapping, position calculation and authorization rules.
- [ ] Integration tests with Testcontainers cover every endpoint’s happy path and main failure.
- [ ] Migrations apply cleanly to an empty database.
- [ ] The playground compiles and runs.

### Learnings to note

- C#: records, pattern matching, nullable reference types, LINQ, generics, extension methods, async/await, `CancellationToken`
- ASP.NET Core: the middleware pipeline, Minimal APIs and route groups, typed results, controllers, endpoint filters
- Dependency injection lifetimes and the options pattern
- EF Core: DbContext, Fluent API configuration, migrations, relationships, `Include` versus projection, tracking, global filters, concurrency tokens, `ExecuteUpdate`
- Dapper and when to use it instead of EF Core
- FluentValidation and ProblemDetails
- Identity, JWT, refresh-token rotation, policies, resource-based authorization
- Fractional indexing for ordering
- Caching with HybridCache and invalidation
- Integration testing with WebApplicationFactory and Testcontainers

### Demo day

Demonstrate, using the `.http` file or Scalar UI: register and sign in; create a workspace and invite a second user; create a board with lists and cards; move a card between lists; trigger a validation error, a 403 as a viewer and a 409 by saving a stale card; upload an attachment; run a search; show the activity log; run the full test suite. Then submit the demo-day write-up, notes and concept index as described in the template at the end.

## Epic 2: UI foundation

Every Boardly screen built as static, responsive, accessible pages with a reusable component library. No API calls yet; pages use hard-coded sample data.

### Features

- As a user, I see a polished sign-in and sign-up screen on phone and desktop.
- As a user, I see my workspaces in a sidebar and my boards as a grid of tiles.
- As a user, I see a board as horizontally scrolling lists of cards, with an “Add list” column.
- As a user, I see a card’s full details in a modal over the board.
- As a user, I see workspace settings with a members table and invitation form.
- As a user, I can switch between light and dark themes.
- As a keyboard user, I can reach and operate every control, and always see where focus is.

### Technical requirements

- Vite + React + TypeScript project with Tailwind CSS v4; components are presentational only (props in, markup out).
- Design tokens (colours, radius, fonts) defined in CSS with `@theme`; dark mode with a class-based custom variant.
- Component library in `components/ui`, each with variants and states: Button, IconButton, Input, Textarea, Select, Checkbox, Avatar, AvatarStack, Badge, Label chip, Card, Modal (dialog), Dropdown menu, Tabs, Tooltip, Toast, Skeleton, EmptyState, Spinner.
- A `cn()` helper using `clsx` and `tailwind-merge`; variants managed with `cva` or plain objects.
- App shell: top bar, collapsible sidebar, content area; responsive down to 360px wide.
- Board layout: horizontal scrolling with CSS Grid or Flexbox, fixed-width lists, scrollable list bodies.
- Semantic HTML throughout: landmarks, headings in order, real buttons and links, labelled form fields.
- `frontend/playground`: plain HTML pages demonstrating semantic structure, forms, Flexbox and Grid patterns, and responsive layouts, mirroring the HTML & Tailwind Handbook chapters.
- A component gallery page showing every component in every variant and state.

### Validations

No runtime validation yet. Each form shows its designed states: default, focused, filled, invalid with an error message, disabled, and submitting.

### Acceptance criteria

- [ ] Every screen in the Designs section exists and matches its wireframe.
- [ ] Every screen works at 360px, 768px and 1280px wide.
- [ ] Light and dark themes both look correct on every screen.
- [ ] Every component appears in the gallery with all variants and states.
- [ ] The whole app can be used with the keyboard alone, with visible focus.
- [ ] Lighthouse accessibility score is at least 95 on every page.
- [ ] No component contains data fetching or business logic.
- [ ] The playground pages open directly in a browser.

### Learnings to note

- Semantic HTML, landmarks and heading structure
- Forms: input types, labels, fieldsets, built-in validation attributes
- Accessibility: keyboard navigation, focus management, ARIA basics, contrast
- The box model, display, positioning, overflow
- Flexbox and Grid, and when to use each
- Responsive design: mobile-first, breakpoints, container queries
- Tailwind: the spacing scale, colours, typography, states, responsive and dark variants, arbitrary values
- Theming with `@theme` and CSS variables
- Building reusable components with variants and `cn()`

### Demo day

Demonstrate: walk through every screen at phone, tablet and desktop widths; toggle dark mode; navigate the board and open a card using only the keyboard; show the component gallery; show the Lighthouse reports. Then submit the write-up, notes and concept index.

## Epic 3: Board application

The Epic 2 screens connected to the Epic 1 API, turning Boardly into a working single-user application.

### Features

- As a visitor, I can sign up and sign in, and stay signed in across page reloads.
- As a user, I am redirected to sign in when my session expires, and returned to where I was afterwards.
- As a user, I can create and switch workspaces, and invite members.
- As a member, I can create, open, rename and archive boards.
- As an editor, I can add, rename and archive lists, and drag them into a new order.
- As an editor, I can add cards, drag them within and between lists, and see the move happen instantly.
- As an editor, I can open a card and edit its title, description, labels, assignees, due date and checklists.
- As a member, I can comment on a card and upload attachments with a progress indicator.
- As a member, I can filter a board by label, assignee and due date, and search across the workspace.
- As a user, I see clear loading, empty and error states everywhere, and toasts confirming actions.

### Technical requirements

- A typed API client in `lib/api` with a base `fetch` wrapper that attaches the access token, refreshes it on 401 and retries once.
- One feature (workspaces list) implemented first with plain `fetch` and `useEffect`, kept alongside the TanStack Query version for reference.
- TanStack Query for all server state: query-key factories per feature, `staleTime` settings, prefetching a board on hover, and mutations that invalidate or update the cache.
- Optimistic updates with rollback for moving cards and lists, ticking checklist items and editing card titles.
- Zod schemas for every API response and form; types inferred from the schemas with `z.infer`.
- React Hook Form with the Zod resolver for every form, showing server-side validation errors from ProblemDetails on the matching fields.
- Zustand for client-only state: auth session, theme, sidebar state and board filters (persisted where useful).
- React Router with nested routes, a protected-route layout, lazy-loaded pages, and the card modal as a nested route.
- dnd-kit for dragging cards and lists, including keyboard dragging; positions calculated with fractional indexing to match the API.
- Error boundaries per route; a global toast system; skeleton loaders while data loads.
- Vitest and React Testing Library tests for components, hooks and forms, with API calls mocked by MSW.
- `frontend/playground`: TypeScript files on types, unions and narrowing, generics and utility types; small React demos of each hook.

### Validations

Client-side Zod schemas mirror the Epic 1 rules exactly, so users get instant feedback; the API remains the source of truth.

| Form | Client rules |
| --- | --- |
| Sign up | Valid email; password policy; display name 2 to 50 characters; confirm password matches |
| Workspace | Name 2 to 60 characters |
| Board, list, card | Title length limits from Epic 1; trimmed; not blank |
| Card description | At most 10,000 characters, with a live counter |
| Due date | Valid date within 5 years |
| Comment | 1 to 5,000 characters |
| Attachment | At most 10 MB and an allowed type, checked before upload |
| Invitation | Valid email |

### Acceptance criteria

- [ ] Every Epic 1 feature is usable through the UI.
- [ ] Dragging a card or list updates the screen immediately and rolls back with an error toast if the API rejects it.
- [ ] Refreshing the page keeps the user signed in; an expired session refreshes silently.
- [ ] Every form shows client errors before submit and server errors after.
- [ ] Every API response is parsed by a Zod schema; a malformed response produces a handled error, not a crash.
- [ ] Loading, empty and error states exist on every page.
- [ ] Cards can be moved with the keyboard.
- [ ] Tests cover the API client, auth flow, forms and the card-move logic.

### Learnings to note

- JavaScript for C# developers: `this`, closures, truthiness, `===`, modules, promises, array methods
- TypeScript: unions, narrowing, generics, utility types, type inference from Zod
- React: components, props, state, effects and their pitfalls, refs, memoisation, custom hooks
- Server state versus client state
- `fetch` versus TanStack Query: caching, invalidation, optimistic updates, prefetching
- Zustand stores, selectors and persistence
- React Hook Form with Zod; mapping ProblemDetails errors to fields
- Routing, protected routes, lazy loading
- Drag and drop with dnd-kit and accessible interactions
- JWT handling on the client and token refresh
- Testing components and hooks with Testing Library and MSW

### Demo day

Demonstrate: sign up, create a workspace and board, build lists and cards, drag cards and lists (with mouse and keyboard), edit a card fully, upload an attachment, filter and search, let the token expire and show silent refresh, stop the API to show error handling, run the test suite. Then submit the write-up, notes and concept index.

## Epic 4: Live collaboration

Multiple people working on the same board at the same time, seeing each other’s changes instantly. Every line in this epic is typed by hand, without AI assistance.

### Features

- As a member, when someone else creates, edits, moves or archives a list or card, I see the change within a second without refreshing.
- As a member, I see who else is currently viewing the board (presence avatars).
- As a member, I see an indicator when someone else is editing the card I have open.
- As a member, if I save a card someone else changed after I opened it, I am told and shown the latest version instead of silently overwriting it.
- As a member, I receive in-app notifications when I am assigned to a card, mentioned in a comment, or a card I follow is due soon.
- As a member, I see an unread notification count and can mark notifications as read.
- As a member, I see new comments appear live in an open card.
- As a member, if my connection drops, the app reconnects automatically and catches up on missed changes.

### Technical requirements

- A SignalR hub with authenticated connections; users join a group per board they open and leave it on navigation.
- Every successful write in the API publishes a domain event; a handler broadcasts a typed message to the board group, excluding the sender’s own connection.
- Messages carry the full updated entity or a precise patch, plus a sequence number per board.
- Frontend SignalR client wrapped in a hook; incoming messages update the TanStack Query cache directly with `setQueryData`.
- Presence tracked in memory per board (Redis in Epic 5), with join, leave and heartbeat handling.
- “Editing” indicators sent as throttled, short-lived signals.
- Conflict handling: the card `RowVersion` is sent with every update; a 409 response opens a conflict dialog showing the latest version.
- Reconnection with exponential backoff; after reconnecting, the client refetches any board whose sequence number has gaps.
- `@mention` parsing in comments; notifications stored in the database and pushed over SignalR.
- A background service that checks for cards due within 24 hours and creates due-soon notifications, using a scope per run.
- An in-process background queue (`Channel<T>`) for sending notifications without slowing requests.
- Integration tests for the hub using a test SignalR client.

### Validations

| Action | Rule |
| --- | --- |
| Join board group | User must be a member of the board |
| Send editing signal | Only for cards on a board the user can edit; throttled to one per 2 seconds |
| Card update | Stale `RowVersion` returns 409 Conflict |
| Mention | Only workspace members can be mentioned |
| Notification | Only the owner can read or mark their notifications |
| Hub messages | Every client-to-server message is validated like an HTTP request |

### Acceptance criteria

- [ ] With two browsers signed in as different users on the same board, every create, edit, move and archive appears in the other browser within one second.
- [ ] Presence avatars update when a user opens or leaves the board.
- [ ] Editing indicators appear and disappear correctly.
- [ ] Concurrent edits to the same card never silently overwrite; the second saver sees the conflict dialog.
- [ ] Mentions, assignments and due-soon reminders all create notifications that appear live.
- [ ] Killing the network and restoring it reconnects automatically and brings the board up to date.
- [ ] A user removed from a board stops receiving its messages immediately.
- [ ] Every line was hand-typed, and every design decision is explained in the demo-day write-up.

### Learnings to note

- WebSockets and how SignalR builds on them: hubs, groups, connections, transports
- Authenticating real-time connections
- Domain events and decoupling side effects from requests
- Updating the client cache from pushed messages
- Presence and heartbeats
- Optimistic concurrency and conflict resolution strategies
- Ordering, sequence numbers, and recovering from missed messages
- Background services, scopes and `Channel<T>` queues
- Throttling and debouncing

### Demo day

Demonstrate with two browsers side by side: live card moves and edits, presence, editing indicators, a deliberate edit conflict, a mention notification, a due-soon reminder, and recovery after disconnecting the network. Walk through the hub and event code and explain each decision without notes. Then submit the write-up, notes and concept index.

## Epic 5: Production

Boardly deployed on the internet, built and released automatically, observable, and able to run on more than one server.

### Features

- As a user, I can reach Boardly at a public HTTPS address and use it from any device.
- As a user, real-time collaboration keeps working when the API runs on several instances.
- As a user, attachments load quickly from cloud storage.
- As the developer, every push runs the build and tests; every merge to main deploys automatically.
- As the developer, I can see logs, metrics and traces for any request, and get alerted when errors spike.
- As the developer, I can roll back a bad release in minutes.

### Technical requirements

- Multi-stage Dockerfiles for the API and the frontend (static files served by Nginx or a static host).
- Docker Compose for the full local stack: API, frontend, PostgreSQL, Redis, and an OpenTelemetry dashboard.
- `IFileStorage` implemented for cloud object storage (Azure Blob Storage or Amazon S3), with signed URLs for downloads.
- Redis for the distributed cache, the SignalR backplane and presence tracking.
- Configuration from environment variables and a secret store; no secrets in the repository or images.
- Forwarded headers, HTTPS, HSTS and a strict CORS policy for the frontend’s origin.
- Liveness and readiness health checks used by the host.
- Database migrations applied by a migration bundle as a pipeline step before the new version starts.
- GitHub Actions: build, test (including Testcontainers), build and push images, deploy to staging automatically and to production on approval.
- OpenTelemetry traces, metrics and logs exported to a monitoring service; alerts on error rate and slow requests.
- At least two API instances running behind the host’s load balancer.
- A load test (k6) proving the API handles the target load, with results recorded.

### Performance targets

Measured with k6 against the staging environment running two API instances, with a seeded database of 50 workspaces, 500 boards and 100,000 cards. These are learning targets for a small deployment, not enterprise numbers.

| Scenario | Load | Target |
| --- | --- | --- |
| Open a board (`GET /boards/{id}`) | 100 requests per second for 5 minutes | p95 under 200 ms, no errors |
| Move a card (`PUT /cards/{id}/move`) | 50 requests per second for 5 minutes | p95 under 150 ms, no errors |
| Workspace search | 20 requests per second | p95 under 300 ms |
| Sign in | 10 requests per second | p95 under 400 ms (password hashing is deliberately slow) |
| Real-time fan-out | 200 connected clients across 20 boards | A change reaches every client on the board within 1 second |
| Attachment upload (5 MB) | 5 concurrent uploads | Completes in under 3 seconds each |
| Mixed realistic traffic | 200 virtual users for 15 minutes | Error rate below 0.1%; CPU below 70% per instance |

Record the actual results in the Epic 5 demo-day write-up. If a target is missed, note the bottleneck found and what was changed.

### Validations

| Check | Rule |
| --- | --- |
| Pipeline | A failing build, test or lint blocks the merge |
| Images | Run as a non-root user; no secrets inside |
| Configuration | The app fails to start if required settings are missing or invalid |
| Uploads | Size and type limits enforced again at the storage layer |
| Rate limits | Auth and write endpoints rate-limited per user and IP |
| Dependencies | `dotnet list package --vulnerable` and `npm audit` pass in the pipeline |

### Acceptance criteria

- [ ] Boardly runs at a public HTTPS URL with the frontend and API on the same domain or a correctly configured CORS origin.
- [ ] `docker compose up` starts the entire stack locally from a fresh clone.
- [ ] A pull request with a failing test cannot be merged.
- [ ] A merge to main reaches staging automatically; production deploys after approval.
- [ ] Two browsers connected to different API instances still see each other’s changes live.
- [ ] A request can be traced end to end in the monitoring tool.
- [ ] An alert fires when errors are triggered deliberately.
- [ ] A rollback to the previous version is demonstrated.
- [ ] Load test results meet the performance targets above, or each miss is explained with its bottleneck and fix.

### Learnings to note

- Containers: images, layers, multi-stage builds, Compose
- Twelve-factor configuration and secret management
- Reverse proxies, TLS, forwarded headers, CORS in production
- Object storage and signed URLs
- Distributed caching and the SignalR backplane
- Health checks, readiness and liveness
- CI/CD pipelines, environments and approvals
- Database migrations in deployment
- Observability: logs, metrics, traces, alerting
- Horizontal scaling and load testing

### Demo day

Demonstrate: open the live URL on a phone and a laptop; collaborate across two instances; push a change and watch it flow through the pipeline to staging and production; trace a request; trigger an alert; roll back. Present the load test results and the final architecture. Then submit the write-up, notes and concept index, and tag the repository `v1.0`.

## Demo day template

An epic is closed only when all three items below are submitted to `docs/demo-days/epic-N/` and committed.

**1. Working document** (`demo.md`)

```markdown
# Epic N: <name> — Demo day

Date:
Time spent: (hours)

## What was built
- Feature: one line each

## How it works
- Short explanation of the main flows and the key design decisions
- Diagram if helpful

## Proof
- Screenshots or a short screen recording link
- Test results (count passed, coverage if measured)

## Acceptance criteria
- [x] Copied from the spec and ticked

## What went wrong and how it was fixed

## Deviations from the spec
- What changed and why (the spec is updated to match)

## Carried over
- Anything unfinished, moved to the next epic
```

**2. Notes** (`notes.md`) One section per item in the epic’s “Learnings to note” list, written in your own words: what it is, when to use it, a short code example, and the file in the repo that shows it. Every important fact also becomes an Anki card.

**3. Concept index** (`docs/CONCEPTS.md`, updated)

| Concept | Where to see it | Epic |
| --- | --- | --- |
| Example: optimistic update with rollback | `frontend/src/features/cards/useMoveCard.ts` | 3 |
| Example: FluentValidation endpoint filter | `backend/src/Boardly.Api/Common/Validation/ValidationFilter.cs` | 1 |

**Closing the epic:** all acceptance criteria ticked, all three documents committed, the repository tagged `epic-N`.
