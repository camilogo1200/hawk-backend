# POS Android — UI States & Feedback

> **Version:** 2.1 (Refined)
> **Date:** 2026-05-20

---

## Overview

The POS UI is reactive and state-driven. Every screen observes `StateFlow` emissions from ViewModels, which in turn observe Room database changes via `Flow`. The UI reflects connectivity status, sync state, BFD state, and operation results in real-time.

---

## Global Status Bar

Present at the top of every screen:

```
┌─────────────────────────────────────────────────────────┐
│  ● Online  │  BFD: OPEN  │  Session: Ana R.  │  14:30  │
└─────────────────────────────────────────────────────────┘

Variations:
┌─────────────────────────────────────────────────────────┐
│  ⚠️ OFFLINE │  BFD: PROV. OPEN │  Session: Ana R. │ 14:30│
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  ⟳ Syncing (3/47) │  BFD: OPEN  │  Session: Ana R.     │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│  ● Online  │  BFD: CLOSED  │  No active session  │ 18:05│
└─────────────────────────────────────────────────────────┘
```

### Status Bar States

| Element | States | Visual |
|---------|--------|--------|
| Connectivity | Online, Offline, Syncing | Green dot, yellow warning, spinner |
| BFD | OPEN, PROVISIONALLY_OPEN, CLOSED, NO_BFD | Green text, yellow text, red text, gray text |
| Session | Active (name), No session | Staff name, "No active session" |
| Clock | Device time | HH:mm |
| Pending sync | Count when offline | Badge with count |

---

## Screen States Pattern

Every screen follows a consistent state pattern:

```kotlin
sealed interface ScreenState<T> {
    data class Loading<T>(val message: String = "") : ScreenState<T>
    data class Content<T>(val data: T) : ScreenState<T>
    data class Error<T>(val message: String, val retryable: Boolean) : ScreenState<T>
    data class Empty<T>(val message: String) : ScreenState<T>
}

// Usage in ViewModel
class SaleViewModel : ViewModel() {
    private val _state = MutableStateFlow<ScreenState<SaleUiModel>>(ScreenState.Loading())
    val state: StateFlow<ScreenState<SaleUiModel>> = _state.asStateFlow()
}

// Usage in Composable
@Composable
fun SaleScreen(viewModel: SaleViewModel) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    
    when (val s = state) {
        is ScreenState.Loading -> LoadingIndicator(s.message)
        is ScreenState.Content -> SaleContent(s.data)
        is ScreenState.Error -> ErrorMessage(s.message, s.retryable, onRetry = { viewModel.retry() })
        is ScreenState.Empty -> EmptyState(s.message)
    }
}
```

---

## Loading States

### Bootstrap Loading (App Startup)

```
┌─────────────────────────────────────────┐
│                                          │
│           HAWK POS                       │
│                                          │
│  Loading session...                      │
│                                          │
│  ✅ Business Day           loaded        │
│  ✅ Permissions             loaded        │
│  ⟳ Product catalog         loading...    │
│  ○  Money position          pending       │
│  ○  Pending sales           pending       │
│  ○  Sync updates            pending       │
│                                          │
│  ━━━━━━━━━━━━━━━━━━━━━░░░░░░  60%       │
│                                          │
└─────────────────────────────────────────┘
```

### Checkout Processing

```
┌─────────────────────────────────────────┐
│          Processing Payment...          │
│                                          │
│              ⟳ (spinner)                │
│                                          │
│    Total: $150.00                        │
│    Method: Cash                          │
│    Received: $200.00                     │
│                                          │
│    Please wait...                        │
│                                          │
│    [Cancel] (disabled after server call) │
└─────────────────────────────────────────┘
```

### Sync Progress

```
┌─────────────────────────────────────────┐
│          Syncing Operations...           │
│                                          │
│  Phase: Pushing offline operations       │
│  ━━━━━━━━━━━━━━━━━━━░░░░░░░  12/47      │
│                                          │
│  ✅ BFD open                  accepted   │
│  ✅ Session open              accepted   │
│  ✅ Cash sale (OFF-0035)      accepted   │
│  ⟳ Cash sale (OFF-0036)      processing │
│  ○  Cash sale (OFF-0037)      pending    │
│  ...                                     │
│                                          │
│  Do not close the app during sync        │
└─────────────────────────────────────────┘
```

---

## Error States

### Network Error

```
┌─────────────────────────────────────────┐
│  ❌ Connection Error                     │
│                                          │
│  Could not reach the server.             │
│  Check your internet connection.         │
│                                          │
│  [Retry]  [Work Offline]                 │
└─────────────────────────────────────────┘
```

### Checkout Error

```
┌─────────────────────────────────────────┐
│  ❌ Payment Failed                       │
│                                          │
│  Card declined by payment processor.     │
│  Error: Insufficient funds               │
│                                          │
│  Sale has been reverted to draft.        │
│                                          │
│  [Try Again]  [Change Payment Method]    │
└─────────────────────────────────────────┘
```

### Sync Rejection Alert

```
┌─────────────────────────────────────────┐
│  ⚠️ Operations Require Review           │
│                                          │
│  3 operations were rejected during sync: │
│                                          │
│  ❌ Sale OFF-0041: "BFD was closed at   │
│     17:00, sale recorded at 17:15"       │
│  ❌ Refund OFF-0043: "Original sale not  │
│     found on server"                     │
│  ⚠️ Void OFF-0042: "Accepted but        │
│     flagged — manager permissions were   │
│     revoked at 16:00"                    │
│                                          │
│  [Acknowledge]  [View Details]           │
└─────────────────────────────────────────┘
```

### BFD Validation Error

```
┌─────────────────────────────────────────┐
│  🔒 Business Day Not Open               │
│                                          │
│  Cannot perform operations without an    │
│  open business day.                      │
│                                          │
│  Contact your branch manager to open     │
│  the business day.                       │
│                                          │
│  [OK]                                    │
└─────────────────────────────────────────┘
```

### BFD Close Blocked — Open Sessions (v2.1, manager)

```
┌─────────────────────────────────────────┐
│  ⚠ Cannot close — sessions still open   │
│                                          │
│  👤 Ana Ruiz · device-42 · since 08:15   │
│     [ 🔔 Remind ]   [ ⛔ Force-close ]    │
│                                          │
│  [ Begin Last Call ]         [ Retry ]   │
└─────────────────────────────────────────┘
```
Rendered directly from the 409 `BFD_CLOSE_BLOCKED_OPEN_SESSIONS` payload — no extra fetch.

### Last Call Banner (v2.1, all devices during CLOSING)

```
┌─────────────────────────────────────────┐
│ 🔶 Day is closing — last call            │
│ Finish current sales, then close your    │
│ session. No new sessions can open.       │
└─────────────────────────────────────────┘
```
Persistent (like the offline banner) until BFD closes or reverts to OPEN.

### Session Force-Closed (v2.1, affected device)

```
┌─────────────────────────────────────────┐
│  ⛔ Session closed by manager            │
│                                          │
│  Your session was closed by Carlos M.    │
│  Reason: device offline.                 │
│  Contact your manager before continuing. │
│                                          │
│  [OK — Sign Out]                         │
└─────────────────────────────────────────┘
```
Immediate-action notification: locks the session screen; pending local ops route to the exception queue on sync.

### Order Balance Gate (v2.1, handover blocked)

```
┌─────────────────────────────────────────┐
│  ⚠ Balance pending: $50.00               │
│  Delivery requires full payment at this  │
│  branch.                                 │
│                                          │
│  [ 💵 Take Payment First ]                │
└─────────────────────────────────────────┘
```
Structured rejection with resolving action — same UX pattern as the 409 close.

### Credential Expiry

```
┌─────────────────────────────────────────┐
│  🔒 Offline Credentials Expired         │
│                                          │
│  Your offline credentials are older      │
│  than the allowed limit (48 hours).      │
│                                          │
│  An internet connection is required      │
│  to re-authenticate.                     │
│                                          │
│  [OK]                                    │
└─────────────────────────────────────────┘
```

---

## Offline Indicators

### Persistent Offline Banner

When offline, a persistent banner is shown below the status bar:

```
┌─────────────────────────────────────────────────────────┐
│  ⚠️ OFFLINE MODE                                        │
│  Last connected: Today 08:15 │ Pending sync: 12 ops     │
│  Credential expires in: 33h  │ Catalog age: 6h          │
└─────────────────────────────────────────────────────────┘
```

### Offline-Created Records

All records created offline show a sync indicator:

```
Sale receipt:
┌─────────────────────────────────────────┐
│  Receipt: OFF-BRF007-0042               │
│  ⚠️ Pending server confirmation         │
│                                          │
│  Total: $150.00                          │
│  Cash received: $200.00                  │
│  Change: $50.00                          │
│                                          │
│  [Print Receipt]  [New Sale]             │
└─────────────────────────────────────────┘

After sync:
┌─────────────────────────────────────────┐
│  Receipt: RCP-2026-05-20-0042           │
│  ✅ Confirmed by server                  │
│                                          │
│  (same content)                          │
└─────────────────────────────────────────┘
```

### Operation-Specific Offline Restrictions

When a user attempts a disallowed offline operation:

```
Card refund attempt while offline:
┌─────────────────────────────────────────┐
│  ⛔ Not Available Offline                │
│                                          │
│  Card refunds require an active          │
│  internet connection.                    │
│                                          │
│  The payment processor must authorize    │
│  the refund.                             │
│                                          │
│  [OK]                                    │
└─────────────────────────────────────────┘
```

---

## Notification System

### In-App Notifications

```kotlin
sealed interface PosNotification {
    val id: String
    val timestamp: Instant
    val priority: Priority
    
    data class SyncCompleted(
        override val id: String,
        override val timestamp: Instant,
        override val priority: Priority = Priority.INFO,
        val accepted: Int,
        val rejected: Int,
        val flagged: Int
    ) : PosNotification
    
    data class ApprovalRequest(
        override val id: String,
        override val timestamp: Instant,
        override val priority: Priority = Priority.HIGH,
        val type: String,
        val requestedBy: String,
        val details: String
    ) : PosNotification
    
    data class PriceChanged(
        override val id: String,
        override val timestamp: Instant,
        override val priority: Priority = Priority.MEDIUM,
        val productName: String,
        val oldPrice: BigDecimal,
        val newPrice: BigDecimal
    ) : PosNotification
    
    data class OperationRejected(
        override val id: String,
        override val timestamp: Instant,
        override val priority: Priority = Priority.HIGH,
        val operationId: String,
        val reason: String
    ) : PosNotification
    
    enum class Priority { LOW, INFO, MEDIUM, HIGH, CRITICAL }
}
```

### Notification Display

```
High priority (approval request, rejection):
  → Full-screen modal overlay
  → Sound alert
  → Does not auto-dismiss

Medium priority (price change, sync complete):
  → Toast/snackbar at bottom
  → Auto-dismiss after 5 seconds
  → Tap to view details

Low/Info priority:
  → Badge on notification bell icon
  → Viewable in notification drawer
```

---

## Confirmation Dialogs

### Destructive Actions

```
Void sale:
┌─────────────────────────────────────────┐
│  Void Sale?                              │
│                                          │
│  This will void sale OFF-BRF007-0042     │
│  Total: $150.00                          │
│                                          │
│  Manager approval is required.           │
│                                          │
│  [Cancel]  [Request Void]                │
└─────────────────────────────────────────┘
```

### End of Day

```
Close business day:
┌─────────────────────────────────────────┐
│  Close Business Day?                     │
│                                          │
│  Date: 2026-05-20                       │
│  Open sessions: 0                        │
│  Total transactions: 65                  │
│                                          │
│  ⚠️ This action cannot be undone.       │
│  A daily snapshot will be created.        │
│                                          │
│  [Cancel]  [Close Day]                   │
└─────────────────────────────────────────┘
```

---

## Accessibility

| Feature | Implementation |
|---------|---------------|
| Screen reader support | All elements have `contentDescription` |
| High contrast mode | Follows system accessibility settings |
| Font scaling | Supports system font size up to 200% |
| Touch targets | Minimum 48dp x 48dp for all interactive elements |
| Color-independent indicators | Icons + text accompany all color-coded statuses |
| Haptic feedback | Vibration on successful sale, error states |

---

## Theme & Branding

```kotlin
// Status colors (used consistently throughout the app)
object PosColors {
    val online = Color(0xFF4CAF50)         // Green
    val offline = Color(0xFFFFC107)        // Amber
    val error = Color(0xFFF44336)          // Red
    val syncing = Color(0xFF2196F3)        // Blue
    val provisional = Color(0xFFFF9800)    // Orange
    val confirmed = Color(0xFF4CAF50)      // Green
    val rejected = Color(0xFFF44336)       // Red
    val flagged = Color(0xFFFF9800)        // Orange
}
```

---

## Performance Considerations

| Concern | Approach |
|---------|----------|
| Large product grids | `LazyVerticalGrid` with pagination. Load visible products first, prefetch adjacent pages. |
| Sale line updates | Incremental recalculation. Only recompute affected totals on line change. |
| Room query performance | Indexed queries on `sync_status`, `local_timestamp`, `bfd_id`. No full-table scans. |
| UI responsiveness | All database and network operations on `Dispatchers.IO`. UI thread only renders state. |
| Memory management | Image/thumbnail caching with size limits. Product images loaded on-demand. |
| Bootstrap speed | Progressive rendering — show each section as its data arrives. No waiting for all requests. |
