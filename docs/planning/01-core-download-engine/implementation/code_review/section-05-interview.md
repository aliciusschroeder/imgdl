# Section 05 Code Review Interview

## Auto-fixes (applying without user input)

1. **CRITICAL: Early return in h2_action leaks dead connections** → Restructure to clean dead connections first, then find ready connection
2. **CRITICAL: H2 at-capacity hang** → Add `notify_h2_complete()` method for transport layer, add timeout on wait loop
3. **IMPORTANT: Timeout on first TCP address aborts** → Continue to next address on timeout
4. **IMPORTANT: acquire loop no iteration bound** → Add iteration limit
5. **IMPORTANT: open_and_insert panic** → Replace .expect() with safe handling
6. **SUGGESTION: Static noop waker** → Use std::task::Waker::noop() or LazyLock
7. **NITPICK: Test variable naming** → Rename h1/h2 to handle1/handle2

## User decisions

1. **IMPORTANT: No Drop-based H1 return** → User chose: "Defer to transport" - keep manual return_h1_connection(), transport layer will handle it

## Let go (not fixing)

1. **SUGGESTION: HostKey String allocation** → Premature optimization, not worth the complexity
2. **SUGGESTION: notify_one vs notify_waiters** → notify_one is correct for connection pools; woken task that fails to acquire should re-notify (transport layer responsibility)
3. **SUGGESTION: Missing H2 builder config test** → Builder config is internal; tested indirectly through pool behavior
4. **IMPORTANT: Missing concurrent acquire test** → Complex to test properly; TOCTOU prevention is structural (Mutex + opening_count)
5. **IMPORTANT: Missing connections_per_host limit test** → Will add a basic test
6. **NITPICK: return_h1_connection silent ignore** → Low value, transport layer will handle
