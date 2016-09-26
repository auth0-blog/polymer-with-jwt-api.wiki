There are several steps to renaming views in the Polymer starter kit. Follow these steps:

* Rename necessary view files (important: names require a dash)
* Rename the DOM module IDs and references in each view
* Edit `my-app.html` routing and navigation
* Edit `polymer.json` references

# Rename files

> NOTE: names must contain at least one hyphen. This is in accordance with the [Web Components spec](https://www.w3.org/TR/custom-elements/#valid-custom-element-name).

Change the following file names in the file structure:

```
/src
  |-- my-view1.html
  |-- my-view2.html
  |-- my-view3.html
  |-- my-view404.html
```

To:

```
/src
  |-- home-quotes.html
  |-- register-login.html
  |-- secret-quotes.html
  |-- not-found.html
```
# Edit the view files

Rename `dom-module` IDs within each view. This involves changing:

`<dom-module id="my-view1">` to `<dom-module id="home-quotes">`

In the `<script>` tag, change:

```
Polymer({
    is: 'my-view1',
...
```

To:

```
    is: 'home-quotes',
```

Make these changes in all affected view files.

# Update `my-app.html`

Navigate to: `src/my-app.html`

Change:

```
...
<iron-selector selected="[[page]]" attr-for-selected="name" class="drawer-list" role="navigation">
    <a name="view1" href="/view1">View One</a>
    <a name="view2" href="/view2">View Two</a>
    <a name="view3" href="/view3">View Three</a>
</iron-selector>
...
```

to:

```
<iron-selector selected="[[page]]" attr-for-selected="name" class="drawer-list" role="navigation">
    <a name="home-quotes" href="/home-quotes">Home</a>
    <a name="register-login" href="/register-login">Register / Log In</a>
    <a name="secret-quotes" href="/secret-quotes">Secret Quotes</a>
</iron-selector>
```

Change:

```
...
<iron-pages
  selected="[[page]]"
  attr-for-selected="name"
  fallback-selection="view404"
  role="main">
    <my-view1 name="view1"></my-view1>
    <my-view2 name="view2"></my-view2>
    <my-view3 name="view3"></my-view3>
    <my-view404 name="view404"></my-view404>
</iron-pages>
...
```

To:

```
...
<iron-pages
  selected="[[page]]"
  attr-for-selected="name"
  fallback-selection="not-found"
  role="main">
    <home-quotes name="home-quotes"></home-quotes>
    <register-login name="register-login"></register-login>
    <secret-quotes name="secret-quotes"></secret-quotes>
    <not-found name="not-found"></not-found>
</iron-pages>
...
```

In the `<script>` tag, change:

```
...
 _routePageChanged: function(page) {
    this.page = page || 'view1';
},

_pageChanged: function(page) {
    // Load page import on demand. Show 404 page if fails
    var resolvedPageUrl = this.resolveUrl('my-' + page + '.html');
    this.importHref(resolvedPageUrl, null, this._showPage404, true);
},

_showPage404: function() {
    this.page = 'view404';
}
...
```

To:

```
...
 _routePageChanged: function(page) {
    this.page = page || 'home-quotes';
},

_pageChanged: function(page) {
    // Load page import on demand. Show 404 page if fails
    var resolvedPageUrl = this.resolveUrl(page + '.html');
    this.importHref(resolvedPageUrl, null, this._showPage404, true);
},

_showPage404: function() {
    this.page = 'not-found';
}
...
```

# Update `polymer.json`

Open `polymer.json` and update the file names in the `fragments` array:

```
...
"fragments": [
    "src/home-quotes.html",
    "src/register-login.html",
    "src/secret-quotes.html",
    "src/not-found.html"
  ],
...
```