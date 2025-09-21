# Chapter 5: Dynamic Content Swapping Strategies - The Art of the Smooth Transition

## The Swap Philosophy: It's Not What You Replace, It's How You Replace It

In 2025, we've realized that changing content on a page is like changing clothes—you can do it quickly and awkwardly in public, or you can do it smoothly in a way that nobody notices the transition. HTMX gives you a dressing room with multiple mirrors and a personal stylist.

## The Swap Strategies: Your Content Choreography Toolkit

### innerHTML: The Classic Replace

The default swap. It's like renovating your house by keeping the walls but changing everything inside.

```html
<!-- Simple innerHTML swap -->
<div id="content" hx-get="/api/content" hx-swap="innerHTML">
    <p>This content will be replaced</p>
    <p>But the div remains</p>
</div>

<!-- Server returns: -->
<!-- <p>New content appears</p> -->
<!-- <p>Inside the same div</p> -->
```

### outerHTML: The Total Makeover

Sometimes you need to replace the entire element, container and all.

```html
<!-- Replace the entire element -->
<div id="replaceable"
     hx-get="/api/new-element"
     hx-swap="outerHTML"
     class="old-style">
    I will be completely replaced
</div>

<!-- Server returns: -->
<!-- <div id="replaceable" class="new-style">
    Completely new element!
</div> -->
```

### beforebegin & afterend: The Siblings

Adding content around an element without touching the element itself.

```html
<!-- Add before element -->
<button hx-get="/api/notification"
        hx-target="#messages"
        hx-swap="beforebegin">
    Add Notification Above
</button>
<div id="messages">Existing messages</div>

<!-- Add after element -->
<div id="content">Main content</div>
<button hx-get="/api/related"
        hx-target="#content"
        hx-swap="afterend">
    Load Related Content
</button>
```

### afterbegin & beforeend: The Child Managers

Perfect for adding items to lists without replacing existing content.

```html
<!-- Prepend to list -->
<ul id="notifications"
    hx-get="/api/new-notifications"
    hx-trigger="every 10s"
    hx-swap="afterbegin">
    <li>Older notification</li>
</ul>

<!-- Append to list -->
<ul id="activity-log"
    hx-get="/api/latest-activity"
    hx-trigger="every 5s"
    hx-swap="beforeend">
    <li>Earlier activity</li>
</ul>
```

### delete: The Vanisher

Sometimes the best content is no content.

```html
<div id="dismissable"
     hx-delete="/api/dismiss"
     hx-target="this"
     hx-swap="delete swap:0.5s">
    <button hx-trigger="click">Dismiss</button>
    <p>Click to make me disappear smoothly</p>
</div>
```

### none: The Silent Operator

When you need the request but not the response.

```html
<button hx-post="/api/analytics/track"
        hx-swap="none"
        hx-vals='{"event": "button_clicked"}'>
    Track Click (no UI change)
</button>
```

## Swap Timing: The Choreography of Change

### The Basic Timing

```html
<!-- Immediate swap (default) -->
<div hx-get="/api/fast" hx-swap="innerHTML">
    Swaps immediately
</div>

<!-- Delayed swap -->
<div hx-get="/api/content" hx-swap="innerHTML swap:1s">
    Waits 1 second before swapping
</div>

<!-- Settle timing (for CSS transitions) -->
<div hx-get="/api/animated" hx-swap="innerHTML settle:500ms">
    Settles after 500ms for CSS transitions
</div>
```

### Advanced Timing Patterns

```html
<!-- Coordinated animation -->
<style>
    .fade-me-out {
        transition: opacity 0.3s ease-out;
    }
    .fade-me-out.htmx-swapping {
        opacity: 0;
    }
    .fade-me-in {
        transition: opacity 0.3s ease-in;
    }
    .fade-me-in.htmx-added {
        opacity: 1;
    }
</style>

<div id="smooth-swap"
     hx-get="/api/content"
     hx-swap="outerHTML swap:0.3s settle:0.3s"
     class="fade-me-out fade-me-in">
    I fade out and in smoothly
</div>
```

## Out-of-Band Swaps: The Surgical Strikes

Update multiple parts of the page with one request. It's like having a surgical team that operates on different organs simultaneously.

```html
<!-- Main target -->
<div hx-get="/api/user-action">
    <button hx-trigger="click">Update Everything</button>
    <div id="main-content">
        Main content updates here
    </div>
</div>

<!-- Out-of-band targets elsewhere on the page -->
<div id="notification-count">0</div>
<div id="user-status">Offline</div>

<!-- Server response: -->
<!--
<div id="main-content">
    Updated main content
</div>
<div id="notification-count" hx-swap-oob="true">5</div>
<div id="user-status" hx-swap-oob="true">Online</div>
-->
```

### Advanced OOB Patterns

```html
<!-- Multiple OOB with different swap styles -->
<!-- Server response: -->
<!--
<div id="main">Main update</div>
<div id="sidebar" hx-swap-oob="innerHTML">New sidebar content</div>
<li hx-swap-oob="afterbegin:#messages">New message</li>
<div id="old-element" hx-swap-oob="delete"></div>
-->

<!-- Conditional OOB updates -->
<div id="cart-count">0</div>
<div id="cart-total">$0.00</div>

<!-- Server can choose what to update: -->
<!--
<div id="product-added">Product added!</div>
<div id="cart-count" hx-swap-oob="true">5</div>
<div id="cart-total" hx-swap-oob="true">$99.99</div>
-->
```

## Morphing: The Smooth Operator (2025 Edition)

With the morphing extension, content doesn't just swap—it transforms like a CGI effect from a blockbuster movie.

```html
<head>
    <script src="https://unpkg.com/htmx.org/dist/ext/morphdom-swap.js"></script>
</head>

<body hx-ext="morphdom-swap">
    <div hx-get="/api/evolving-content"
         hx-swap="morphdom"
         hx-trigger="every 2s">
        <h2>Stats Dashboard</h2>
        <p>Users: <span id="users">100</span></p>
        <p>Revenue: <span id="revenue">$1,000</span></p>
        <ul id="recent-activity">
            <li>User A logged in</li>
            <li>User B made purchase</li>
        </ul>
    </div>
</body>

<!-- Morphdom intelligently updates only changed parts -->
<!-- Maintains form state, scroll position, and focus -->
```

## Scroll Management: Keeping Your Users Oriented

### Basic Scroll Control

```html
<!-- Scroll to top after swap -->
<div hx-get="/api/new-page"
     hx-swap="innerHTML scroll:top">
    Load and scroll to top
</div>

<!-- Scroll to bottom (chat-style) -->
<div id="chat-messages"
     hx-get="/api/messages"
     hx-swap="beforeend scroll:bottom"
     hx-trigger="every 2s">
    <div>Message 1</div>
    <div>Message 2</div>
</div>

<!-- Show specific element -->
<div hx-get="/api/content"
     hx-swap="innerHTML show:window:top">
    Scroll window to show top of this element
</div>
```

### Advanced Scroll Patterns

```html
<!-- Smooth scrolling with CSS -->
<style>
    html {
        scroll-behavior: smooth;
    }
</style>

<div hx-get="/api/section"
     hx-swap="innerHTML show:#important-part:top">
    Load and scroll to specific element
</div>

<!-- Preserve scroll position -->
<div hx-get="/api/refresh"
     hx-swap="innerHTML"
     hx-on::before-swap="window.scrollPos = window.scrollY"
     hx-on::after-swap="window.scrollTo(0, window.scrollPos)">
    Refreshes without losing scroll position
</div>
```

## Focus Management: Accessibility Matters

```html
<!-- Auto-focus after swap -->
<form hx-post="/api/form"
      hx-swap="innerHTML focus-scroll:true">
    <input name="field1">
    <button type="submit">Submit</button>
</form>

<!-- Server returns form with error: -->
<!--
<input name="field1" class="error" autofocus>
<span class="error-message">This field is required</span>
<button type="submit">Submit</button>
-->

<!-- Focus management with JavaScript -->
<div hx-get="/api/content"
     hx-swap="innerHTML"
     hx-on::after-swap="this.querySelector('input')?.focus()">
    Content with auto-focused input
</div>
```

## CSS Transitions: Making Swaps Beautiful

### The Fade Pattern

```html
<style>
    @keyframes fadeIn {
        from { opacity: 0; transform: translateY(10px); }
        to { opacity: 1; transform: translateY(0); }
    }

    .fade-me.htmx-swapping {
        opacity: 0;
        transition: opacity 200ms ease-out;
    }

    .fade-me {
        animation: fadeIn 200ms ease-out;
    }
</style>

<div class="fade-me"
     hx-get="/api/content"
     hx-swap="outerHTML swap:200ms">
    I fade beautifully
</div>
```

### The Slide Pattern

```html
<style>
    .slide-me {
        overflow: hidden;
        transition: max-height 0.3s ease-out;
        max-height: 1000px;
    }

    .slide-me.htmx-swapping {
        max-height: 0;
    }
</style>

<div class="slide-me"
     hx-get="/api/collapsible"
     hx-swap="outerHTML swap:0.3s">
    I slide in and out
</div>
```

### The View Transition API (2025 Hotness)

```html
<style>
    @view-transition {
        navigation: auto;
    }

    ::view-transition-old(content) {
        animation: fade-out 200ms ease-out;
    }

    ::view-transition-new(content) {
        animation: fade-in 200ms ease-out;
    }

    @keyframes fade-out {
        to { opacity: 0; }
    }

    @keyframes fade-in {
        from { opacity: 0; }
    }
</style>

<div hx-get="/api/content"
     hx-swap="innerHTML transition:true"
     style="view-transition-name: content">
    Smooth transition with View Transitions API
</div>
```

## Swap Strategies for Different Use Cases

### The Infinite Scroll

```html
<div id="article-container">
    <article>Article 1</article>
    <article>Article 2</article>

    <div hx-get="/api/articles?page=2"
         hx-trigger="revealed"
         hx-swap="outerHTML"
         hx-indicator="#loading"
         class="load-trigger">
        <span id="loading" class="htmx-indicator">Loading...</span>
    </div>
</div>

<!-- Server returns: -->
<!--
<article>Article 3</article>
<article>Article 4</article>
<div hx-get="/api/articles?page=3"
     hx-trigger="revealed"
     hx-swap="outerHTML"
     class="load-trigger">
    <span id="loading" class="htmx-indicator">Loading...</span>
</div>
-->
```

### The Tab Interface

```html
<div class="tabs">
    <button hx-get="/api/tab1"
            hx-target="#tab-content"
            hx-swap="innerHTML transition:true"
            class="active">Tab 1</button>
    <button hx-get="/api/tab2"
            hx-target="#tab-content"
            hx-swap="innerHTML transition:true">Tab 2</button>
    <button hx-get="/api/tab3"
            hx-target="#tab-content"
            hx-swap="innerHTML transition:true">Tab 3</button>
</div>

<div id="tab-content">
    <!-- Tab content appears here -->
</div>

<script>
// Update active tab styling
document.querySelectorAll('.tabs button').forEach(btn => {
    btn.addEventListener('click', function() {
        document.querySelector('.tabs .active')?.classList.remove('active');
        this.classList.add('active');
    });
});
</script>
```

### The Modal Pattern

```html
<!-- Trigger -->
<button hx-get="/api/modal/user/123"
        hx-target="body"
        hx-swap="beforeend">
    Show User Details
</button>

<!-- Server returns: -->
<!--
<div class="modal-backdrop" onclick="this.remove()">
    <div class="modal" onclick="event.stopPropagation()">
        <button onclick="this.closest('.modal-backdrop').remove()"
                class="close">×</button>
        <h2>User Details</h2>
        <p>User information here...</p>
    </div>
</div>
-->

<style>
    .modal-backdrop {
        position: fixed;
        top: 0; left: 0; right: 0; bottom: 0;
        background: rgba(0,0,0,0.5);
        display: flex;
        align-items: center;
        justify-content: center;
        animation: fadeIn 200ms;
    }

    .modal {
        background: white;
        padding: 2rem;
        border-radius: 8px;
        animation: slideUp 200ms;
    }

    @keyframes fadeIn {
        from { opacity: 0; }
    }

    @keyframes slideUp {
        from { transform: translateY(20px); opacity: 0; }
    }
</style>
```

## Performance Optimization with Smart Swapping

### Selective Updates

```html
<!-- Use hx-select to extract specific parts -->
<div hx-get="/api/full-page"
     hx-select="#just-this-part"
     hx-swap="innerHTML">
    Only extracts and swaps #just-this-part from response
</div>

<!-- Use hx-select-oob for multiple selections -->
<div hx-get="/api/dashboard"
     hx-select="#main-stats"
     hx-select-oob="#notifications,#user-menu"
     hx-swap="innerHTML">
    Updates main content and selected out-of-band elements
</div>
```

### Preserving State

```html
<!-- Preserve form inputs during swap -->
<div hx-get="/api/form-update"
     hx-swap="innerHTML"
     hx-preserve="true">
    <form>
        <input id="preserve-me" type="text" value="User input">
        <div id="dynamic-content">Updates without losing input</div>
    </form>
</div>

<!-- Manual state preservation -->
<div hx-get="/api/update"
     hx-swap="innerHTML"
     hx-on::before-swap="window.savedValue = this.querySelector('input').value"
     hx-on::after-swap="this.querySelector('input').value = window.savedValue">
    <input type="text">
</div>
```

## Summary: You're Now a Swap Choreographer

Content swapping in HTMX isn't just about replacing HTML—it's about creating seamless, beautiful transitions that make your application feel alive. You now know how to:

- Choose the right swap strategy for any situation
- Time your swaps for maximum smoothness
- Update multiple page areas with surgical precision
- Create beautiful transitions that would make a film editor jealous
- Manage scroll and focus for perfect UX
- Optimize performance while maintaining state

Your HTML now changes content like a shape-shifter in a sci-fi movie—smoothly, purposefully, and with style.

---

*Next: Chapter 6 - Forms, Validation, and User Input (Where we make form handling so smooth, users will actually enjoy filling them out. Yes, really.)*