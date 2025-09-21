# Chapter 3: Core Attributes and Basic Interactions - The HTMX Toolbox

## The Magnificent Seven (Plus Their Friends)

If HTMX attributes were a superhero team, these would be the founding members. Each one has a specific superpower, and together they can build almost any interactive experience you can imagine.

## The Request Attributes: Your HTTP Swiss Army Knife

### `hx-get`, `hx-post`, `hx-put`, `hx-patch`, `hx-delete`: The Fab Five

These attributes are like the different moves in your web development martial arts repertoire. Each one sends an HTTP request with the corresponding verb.

```html
<!-- The Classic GET - Fetch and display -->
<button hx-get="/api/users">Load Users</button>

<!-- The POST - Send data to the server -->
<button hx-post="/api/users" hx-vals='{"name": "Alice"}'>
    Create User
</button>

<!-- The PUT - Full update -->
<button hx-put="/api/users/1" hx-vals='{"name": "Alice Updated"}'>
    Update User
</button>

<!-- The PATCH - Partial update (for the sophisticated developer) -->
<button hx-patch="/api/users/1" hx-vals='{"status": "active"}'>
    Activate User
</button>

<!-- The DELETE - Digital destruction -->
<button hx-delete="/api/users/1">Delete User</button>
```

Pro tip from 2025: If you find yourself explaining REST verbs to a junior developer, just show them these examples. It's like REST API training wheels, but the wheels never come off because they work so well.

### The Secret Behind the Scenes

When you click any of these elements, HTMX sends a request with some special headers that your server can use:

```
HX-Request: true
HX-Trigger: the-element-id
HX-Trigger-Name: the-element-name
HX-Target: target-element-id
HX-Current-URL: current-page-url
```

Your server can check these headers to serve different content to HTMX requests versus regular page loads. It's like having a secret handshake with your backend.

## `hx-trigger`: The Event Maestro

This attribute is where things get interesting. It's like giving your HTML elements a personality disorder, but in a good way.

### Basic Triggers

```html
<!-- Click (default for buttons) -->
<button hx-get="/api/data" hx-trigger="click">Click Me</button>

<!-- Change (perfect for inputs) -->
<input hx-post="/api/search"
       hx-trigger="change"
       name="query"
       placeholder="Updates on blur">

<!-- Submit (for forms, obviously) -->
<form hx-post="/api/submit" hx-trigger="submit">
    <!-- form fields -->
</form>

<!-- Load (when element loads) -->
<div hx-get="/api/initial-data" hx-trigger="load">
    Loading...
</div>
```

### Advanced Triggers: Where the Magic Happens

```html
<!-- Delay it like procrastination -->
<input hx-post="/api/search"
       hx-trigger="keyup changed delay:500ms"
       placeholder="Search (waits 500ms after you stop typing)">

<!-- Only when it changes -->
<input hx-post="/api/validate"
       hx-trigger="keyup changed"
       placeholder="Only sends if value actually changed">

<!-- Throttle it like a responsible adult -->
<div hx-get="/api/tracking"
     hx-trigger="mousemove throttle:1s">
    Track mouse (max once per second)
</div>

<!-- When revealed (scroll into view) -->
<div hx-get="/api/more-content"
     hx-trigger="revealed">
    This loads when you scroll to it!
</div>

<!-- Custom events (for the fancy folks) -->
<div hx-get="/api/custom"
     hx-trigger="my-custom-event">
    Triggered by JavaScript events
</div>
```

### Multiple Triggers: Because Why Choose?

```html
<div hx-get="/api/data"
     hx-trigger="click, keyup[key=='Enter'], my-event">
    Click, press Enter, or trigger custom event
</div>
```

### Trigger Modifiers: The Fine-Tuning

```html
<!-- Only trigger once -->
<button hx-post="/api/subscribe"
        hx-trigger="click once">
    Subscribe (works only once)
</button>

<!-- From another element -->
<div hx-get="/api/data"
     hx-trigger="click from:#other-button">
    Triggered by another button
</div>

<!-- With conditions -->
<input hx-get="/api/search"
       hx-trigger="keyup[ctrlKey&&key=='Enter']"
       placeholder="Ctrl+Enter to search">

<!-- Consume the event (stop propagation) -->
<button hx-get="/api/data"
        hx-trigger="click consume">
    Click me (stops bubbling)
</button>
```

## `hx-target`: The Precision Instrument

This attribute answers the age-old question: "Where does the response go?" It's like GPS for your HTTP responses.

### Basic Targeting

```html
<!-- Target by ID -->
<button hx-get="/api/data" hx-target="#result">
    Load into #result
</button>
<div id="result"></div>

<!-- Target self (default) -->
<div hx-get="/api/self-update" hx-target="this">
    I'll replace myself
</div>

<!-- Target by class (first match) -->
<button hx-get="/api/data" hx-target=".content">
    Load into .content
</button>
```

### Advanced Targeting: CSS Selectors on Steroids

```html
<!-- Closest ancestor -->
<tr>
    <td>
        <button hx-delete="/api/rows/1"
                hx-target="closest tr">
            Delete Row
        </button>
    </td>
</tr>

<!-- Next sibling -->
<button hx-get="/api/details"
        hx-target="next .details">
    Show Details
</button>
<div class="details"></div>

<!-- Previous sibling -->
<div class="content"></div>
<button hx-get="/api/update"
        hx-target="previous .content">
    Update Above
</button>

<!-- Find descendant -->
<div hx-target="find .result">
    <button hx-get="/api/data">Load</button>
    <div class="result"></div>
</div>
```

## `hx-swap`: The Smooth Operator

How content gets swapped is just as important as where it goes. This attribute is like choosing between a gentle merge and a hostile takeover.

### The Swap Strategies

```html
<!-- innerHTML (default) - Replace inner content -->
<div hx-get="/api/content" hx-swap="innerHTML">
    This content will be replaced
</div>

<!-- outerHTML - Replace entire element -->
<div hx-get="/api/element" hx-swap="outerHTML">
    This entire div will be replaced
</div>

<!-- beforebegin - Insert before element -->
<div hx-get="/api/prepend" hx-swap="beforebegin">
    New content appears above me
</div>

<!-- afterbegin - Insert at start of element -->
<ul hx-get="/api/first-item" hx-swap="afterbegin">
    <li>I'll have a new sibling above</li>
</ul>

<!-- beforeend - Insert at end of element -->
<ul hx-get="/api/last-item" hx-swap="beforeend">
    <li>I'll have a new sibling below</li>
</ul>

<!-- afterend - Insert after element -->
<div hx-get="/api/append" hx-swap="afterend">
    New content appears below me
</div>

<!-- delete - Remove the target -->
<div hx-delete="/api/remove" hx-swap="delete">
    I will disappear
</div>

<!-- none - Don't swap (useful for side effects) -->
<button hx-post="/api/log" hx-swap="none">
    Log Action (no UI update)
</button>
```

### Swap Modifiers: The Special Effects

```html
<!-- Timing control -->
<div hx-get="/api/content"
     hx-swap="innerHTML swap:1s">
    Swaps after 1 second
</div>

<!-- Settle timing -->
<div hx-get="/api/content"
     hx-swap="innerHTML settle:500ms">
    Settles after 500ms
</div>

<!-- Scroll control -->
<div hx-get="/api/content"
     hx-swap="innerHTML scroll:top">
    Scrolls to top after swap
</div>

<!-- Show element -->
<div hx-get="/api/content"
     hx-swap="innerHTML show:top">
    Shows top of element after swap
</div>

<!-- Focus control -->
<div hx-get="/api/form"
     hx-swap="innerHTML focus-scroll:true">
    Scrolls to focused element
</div>
```

### The Swap Dance: Timing and Transitions

```html
<!-- Smooth swap with CSS transitions -->
<style>
    .fade-out { opacity: 0; transition: opacity 0.5s; }
    .fade-in { opacity: 0; }
    .fade-in.htmx-added { opacity: 1; transition: opacity 0.5s; }
</style>

<div hx-get="/api/content"
     hx-swap="outerHTML swap:0.5s"
     class="fade-in">
    I'll fade in smoothly
</div>
```

## `hx-vals`: The Data Smuggler

Need to send additional data with your requests? `hx-vals` is your secret courier.

```html
<!-- Static JSON values -->
<button hx-post="/api/action"
        hx-vals='{"action": "approve", "id": 123}'>
    Approve
</button>

<!-- Dynamic values with js: prefix -->
<button hx-post="/api/timestamp"
        hx-vals='js:{timestamp: Date.now()}'>
    Send Current Time
</button>

<!-- Computed values -->
<button hx-post="/api/calc"
        hx-vals='js:{sum: document.querySelectorAll("input").length}'>
    Count Inputs
</button>
```

## `hx-include`: The Team Player

Sometimes you need to include values from other elements. That's where `hx-include` shines.

```html
<!-- Include specific input -->
<input id="search-term" name="q" type="text">
<button hx-get="/api/search"
        hx-include="#search-term">
    Search
</button>

<!-- Include multiple elements -->
<input name="firstName" type="text">
<input name="lastName" type="text">
<select name="country">
    <option>USA</option>
    <option>UK</option>
</select>
<button hx-post="/api/submit"
        hx-include="[name='firstName'],[name='lastName'],[name='country']">
    Submit All
</button>

<!-- Include nearest form -->
<form>
    <input name="field1">
    <input name="field2">
    <button hx-post="/api/submit"
            hx-include="closest form">
        Submit Form
    </button>
</form>
```

## `hx-params`: The Gatekeeper

Control which parameters get sent with your requests.

```html
<!-- Include all (default) -->
<form hx-post="/api/submit" hx-params="*">
    <input name="included1">
    <input name="included2">
</form>

<!-- Include none -->
<form hx-post="/api/ping" hx-params="none">
    <input name="ignored">
</form>

<!-- Include specific params -->
<form hx-post="/api/partial" hx-params="email,username">
    <input name="email">
    <input name="username">
    <input name="ignored">
</form>

<!-- Exclude specific params -->
<form hx-post="/api/filtered" hx-params="not password">
    <input name="username">
    <input name="password"> <!-- Not sent -->
</form>
```

## `hx-boost`: The Progressive Enhancement Hero

Want to make your entire site feel like an SPA without writing any JavaScript? Meet `hx-boost`.

```html
<!-- Boost all links and forms in body -->
<body hx-boost="true">
    <!-- All links now use AJAX -->
    <a href="/page1">Page 1</a>
    <a href="/page2">Page 2</a>

    <!-- All forms submit via AJAX -->
    <form action="/submit" method="post">
        <button type="submit">Submit</button>
    </form>
</body>

<!-- Disable boost for specific elements -->
<a href="/download.pdf" hx-boost="false">Download PDF</a>
```

## `hx-push-url`: The History Manager

Control the browser's URL bar and history:

```html
<!-- Update URL with response URL -->
<button hx-get="/page2" hx-push-url="true">
    Go to Page 2
</button>

<!-- Don't update URL -->
<button hx-get="/sidebar" hx-push-url="false">
    Load Sidebar
</button>

<!-- Custom URL -->
<button hx-get="/api/data" hx-push-url="/custom-url">
    Load with Custom URL
</button>
```

## Combining Attributes: The Symphony

The real power comes from combining these attributes:

```html
<!-- The Interactive Search Box -->
<input type="search"
       name="q"
       hx-get="/api/search"
       hx-trigger="keyup changed delay:500ms, search"
       hx-target="#search-results"
       hx-swap="innerHTML"
       hx-indicator="#spinner"
       placeholder="Search as you type...">
<div id="spinner" class="htmx-indicator">Searching...</div>
<div id="search-results"></div>

<!-- The Self-Updating Dashboard Widget -->
<div hx-get="/api/stats"
     hx-trigger="load, every 10s"
     hx-target="this"
     hx-swap="outerHTML"
     class="dashboard-widget">
    <h3>Live Statistics</h3>
    <p>Updates every 10 seconds</p>
</div>

<!-- The Infinite Scroll -->
<div hx-get="/api/posts?page=2"
     hx-trigger="revealed"
     hx-target="this"
     hx-swap="afterend"
     class="load-more-trigger">
    Loading more posts...
</div>

<!-- The Optimistic Delete -->
<li id="item-123" class="item">
    <span>Important Item</span>
    <button hx-delete="/api/items/123"
            hx-target="#item-123"
            hx-swap="outerHTML swap:0.5s"
            hx-confirm="Are you sure?"
            class="delete-btn">
        Delete
    </button>
</li>
```

## Attribute Inheritance: The Family Values

HTMX attributes can be inherited from parent elements, making your HTML DRYer than the Sahara:

```html
<div hx-target="#result" hx-swap="innerHTML">
    <!-- All these buttons inherit target and swap -->
    <button hx-get="/api/1">Load 1</button>
    <button hx-get="/api/2">Load 2</button>
    <button hx-get="/api/3">Load 3</button>

    <!-- Override inheritance -->
    <button hx-get="/api/special"
            hx-target="#special-result">
        Special Load
    </button>
</div>

<div id="result"></div>
<div id="special-result"></div>
```

## The Attributes You'll Use Every Day

Based on extensive research (asking developers in 2025), here are the patterns you'll use most:

### The Form Handler
```html
<form hx-post="/api/contact"
      hx-target="#response"
      hx-swap="innerHTML"
      hx-indicator="#sending">
    <input name="email" type="email" required>
    <textarea name="message" required></textarea>
    <button type="submit">
        Send
        <span id="sending" class="htmx-indicator">Sending...</span>
    </button>
</form>
<div id="response"></div>
```

### The Live Search
```html
<input hx-get="/api/search"
       hx-trigger="input changed delay:500ms"
       hx-target="#results"
       name="q"
       placeholder="Start typing to search...">
<div id="results"></div>
```

### The Modal Trigger
```html
<button hx-get="/api/modal/user/123"
        hx-target="#modal-container"
        hx-swap="innerHTML">
    View Details
</button>
<div id="modal-container"></div>
```

### The Polling Update
```html
<div hx-get="/api/notifications"
     hx-trigger="load, every 30s"
     hx-swap="outerHTML"
     id="notifications">
    <!-- Notifications appear here -->
</div>
```

## Performance Tips: Because Speed Still Matters in 2025

1. **Use `hx-trigger` wisely** - Don't trigger on every keystroke unless necessary
2. **Implement proper caching** - Use HTTP caching headers
3. **Return minimal HTML** - Send only what needs to change
4. **Use `hx-select`** - Extract specific parts from responses
5. **Leverage `hx-boost`** - For site-wide SPA feel with zero effort

## Debugging Your Attributes

When things don't work (and they won't, at first):

```javascript
// Enable debug logging
htmx.logAll();

// Check if element has HTMX
htmx.find("#my-element");

// Trigger HTMX manually
htmx.trigger("#my-element", "click");

// See all HTMX elements
document.querySelectorAll("[hx-get],[hx-post],[hx-put],[hx-delete],[hx-patch]");
```

## Summary: You're Now Fluent in HTMX

These core attributes are your vocabulary for speaking HTMX. You can now:
- Make any HTTP request from any element
- Control when requests happen with surgical precision
- Direct responses exactly where they need to go
- Swap content with style and grace
- Include data from anywhere in your page
- Build complex interactions with simple attributes

It's like learning a new language where every sentence is just an HTML attribute. No grammar rules, no irregular verbs, just straightforward declarations of intent.

---

*Next: Chapter 4 - Advanced Triggers and Event Handling (Where we teach your HTML to respond to everything from clicks to cosmic events)*