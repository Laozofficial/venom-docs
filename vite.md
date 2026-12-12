# Asset Bundling (Vite)

- [Introduction](#introduction)
- [Installation and Setup](#installation)
    - [Installing Node](#installing-node)
    - [Installing Vite](#installing-vite)
    - [Configuring Vite](#configuring-vite)
    - [Loading Your Scripts and Styles](#loading-your-scripts-and-styles)
- [Running Vite](#running-vite)
    - [Refreshing on Save](#refreshing-on-save)
- [Working With JavaScript](#working-with-scripts)
    - [Vue](#vue)
    - [React](#react)
- [Working With Stylesheets](#working-with-stylesheets)
    - [Tailwind CSS](#tailwind-css)
- [Images, Fonts and Other Files](#processing-static-assets)
- [Custom Base URLs](#custom-base-urls)
- [Script and Style Tag Attributes](#script-and-style-attributes)
    - [Content Security Policy Nonce](#content-security-policy-csp-nonce)
    - [Arbitrary Attributes](#arbitrary-attributes)
- [Advanced Customization](#advanced-customization)
- [Deploying](#deploying)
- [Disabling Vite in Tests](#disabling-vite-in-tests)

<a name="introduction"></a>
## Introduction

[Vite](https://vite.dev) is a frontend build tool. While you work it serves your CSS and JavaScript from a development server that updates the browser the moment you save a file. For production it bundles them into small files with a version in their names, so browsers can cache them forever.

Venom connects to Vite the way Laravel does: a small plugin in `vite.config.js`, and a Fang directive, `@vite`, that writes the right `<script>` and `<link>` tags for whichever mode you are in.

You do not need Vite to build a Venom app. Files in `public/` are served as they are, and the [`asset`](/docs/{{version}}/helpers) helper links to them. Reach for Vite when you want instant updates in the browser, a CSS framework such as Tailwind, or a JavaScript framework such as Vue or React.

<a name="installation"></a>
## Installation and Setup

<a name="installing-node"></a>
### Installing Node

Vite runs on Node.js. Check that Node (20.19 or newer) and npm are installed:

```shell
node -v
npm -v
```

If they are not, install the current release from [the Node website](https://nodejs.org).

<a name="installing-vite"></a>
### Installing Vite

A project made by `venom new` already has a `package.json` that lists Vite. Install it from the project's folder:

```shell
npm install
```

<a name="configuring-vite"></a>
### Configuring Vite

Vite is configured in `vite.config.js` in the root of your project. A new project's file holds the `venom` plugin and names the files your pages load, the entry points:

```js
export default defineConfig({
    plugins: [
        venom({ input: ['resources/css/app.css', 'resources/js/app.js'] }),
    ],
})
```

The plugin itself sits at the top of the same file, about thirty lines you can read. It does three things:

- While the dev server runs, it writes the server's address to `public/hot`. That file is how `@vite` knows to load from the dev server.
- It reloads the browser when a view, a route or a translation changes.
- It tells `npm run build` to write the finished files and their `manifest.json` to `public/build`.

`node_modules/`, `public/build/` and `public/hot` are in the project's `.gitignore`.

> [!NOTE]
> The file layout is the one Laravel uses (`public/hot` and `public/build/manifest.json`), so `laravel-vite-plugin` works with Venom too if you prefer it to the built-in plugin.

<a name="loading-your-scripts-and-styles"></a>
### Loading Your Scripts and Styles

Add the `@vite` directive to the `<head>` of your layout, with the entry points the page needs:

```fang
<!doctype html>
<head>
    {{-- ... --}}

    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
```

If you import your CSS from your JavaScript (`import '../css/app.css'`), name only the JavaScript file:

```fang
@vite('resources/js/app.js')
```

While the dev server runs, `@vite` loads Vite's client and your files from it. After a build it writes a tag for each built file, the stylesheets they need, and preload tags for the modules they import.

If you build into a folder other than `public/build`, pass it as the second argument:

```fang
@vite('resources/js/app.js', 'vendor/courier/build')
```

<a name="running-vite"></a>
## Running Vite

There are two ways to run Vite. While you work, start the development server in a second terminal, next to `venom serve`:

```shell
npm run dev
```

Before you deploy, build the files:

```shell
npm run build
```

If a page with `@vite` is opened when neither has been run, Venom raises a `ViteError` that tells you which command to run.

> [!NOTE]
> The dev server uses port 5173 and stops with a clear message if that port is taken. To use another, set `server: { port: 5180 }` in `vite.config.js`.

> [!WARNING]
> If the dev server is closed by force (the terminal window is closed, the machine restarts), `public/hot` may be left behind and pages keep pointing at a server that is gone. Delete `public/hot`, or start `npm run dev` again.

<a name="refreshing-on-save"></a>
### Refreshing on Save

A change to a CSS or JavaScript file shows in the browser without a reload. A change to a file in `resources/views`, `routes` or `lang` reloads the page. Choose other folders with the plugin's `refresh` option:

```js
venom({
    input: ['resources/css/app.css', 'resources/js/app.js'],
    refresh: ['resources/views', 'app/View/Components'],
})
```

<a name="working-with-scripts"></a>
## Working With JavaScript

<a name="vue"></a>
### Vue

Install Vue and its Vite plugin, then add the plugin to `vite.config.js`:

```shell
npm install vue
npm install --save-dev @vitejs/plugin-vue
```

```js
import vue from '@vitejs/plugin-vue'

export default defineConfig({
    plugins: [
        venom({ input: ['resources/js/app.js'] }),
        vue(),
    ],
})
```

Vue's `{{ }}` is also Fang's echo syntax. Put `@` in front of an expression Vue should handle, or wrap the block in [`@verbatim`](/docs/{{version}}/fang#the-at-verbatim-directive).

<a name="react"></a>
### React

Install React and its Vite plugin, and add the plugin the same way:

```shell
npm install react react-dom
npm install --save-dev @vitejs/plugin-react
```

```js
import react from '@vitejs/plugin-react'

export default defineConfig({
    plugins: [
        venom({ input: ['resources/js/app.jsx'] }),
        react(),
    ],
})
```

Files that contain JSX need the `.jsx` or `.tsx` extension. Add `@viteReactRefresh` before `@vite`, so React components update in place while the dev server runs:

```fang
@viteReactRefresh
@vite('resources/js/app.jsx')
```

<a name="working-with-stylesheets"></a>
## Working With Stylesheets

Vite understands plain CSS out of the box, and Sass, Less and Stylus once you install their compiler (`npm install --save-dev sass`). Name the stylesheet as an entry point and load it with `@vite`.

<a name="tailwind-css"></a>
### Tailwind CSS

Install Tailwind and its Vite plugin:

```shell
npm install --save-dev tailwindcss @tailwindcss/vite
```

Add the plugin to `vite.config.js`:

```js
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
    plugins: [
        venom({ input: ['resources/css/app.css', 'resources/js/app.js'] }),
        tailwindcss(),
    ],
})
```

Then import Tailwind in `resources/css/app.css` and tell it where your views are:

```css
@import 'tailwindcss';

@source '../views';
```

<a name="processing-static-assets"></a>
## Images, Fonts and Other Files

Files you reference from CSS or import in JavaScript are versioned by Vite along with the code. To link from a view to a file that only the view uses, list it as an entry point and ask `Vite.asset` for its address:

```js
venom({ input: ['resources/js/app.js', 'resources/images/logo.png'] })
```

```fang
<img src="{{ Vite.asset('resources/images/logo.png') }}" alt="Logo">
```

`Vite.asset` answers with the dev server's address while it runs and with the built file's address after a build.

<a name="custom-base-urls"></a>
## Custom Base URLs

Built files are linked from your app's address: `APP_URL`, or `ASSET_URL` when it is set. To serve them from a CDN, set `ASSET_URL` in the environment of the server:

```ini
ASSET_URL=https://cdn.example.com
```

<a name="script-and-style-attributes"></a>
## Script and Style Tag Attributes

<a name="content-security-policy-csp-nonce"></a>
### Content Security Policy Nonce

To put a [`nonce` attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/nonce) on every tag `@vite` writes, call `useCspNonce` in a middleware and send the same value in your policy header:

```python
from venom import Vite


class AddContentSecurityPolicyHeaders:
    def handle(this, request, next):
        nonce = Vite.useCspNonce()
        response = next(request)
        response.headers['Content-Security-Policy'] = f"script-src 'nonce-{nonce}'"
        return response
```

`Vite.cspNonce()` returns the nonce again, for your own inline scripts. Pass your own value to `useCspNonce(nonce)` if you already have one.

<a name="arbitrary-attributes"></a>
### Arbitrary Attributes

`useScriptTagAttributes` and `useStyleTagAttributes` add attributes to every tag. Call them in the `boot` method of a [service provider](/docs/{{version}}/providers). `True` writes the bare attribute, and `False` leaves it out:

```python
from venom import Vite

Vite.useScriptTagAttributes({
    'data-turbo-track': 'reload',
    'async': True,
    'integrity': False,
})

Vite.useStyleTagAttributes({'data-turbo-track': 'reload'})
```

To decide per file, pass a function. It receives the source path and the address of the file:

```python
Vite.useScriptTagAttributes(
    lambda source, url: {'data-turbo-track': 'reload' if source == 'resources/js/app.js' else False})
```

<a name="advanced-customization"></a>
## Advanced Customization

The `Vite` object carries the rest of the configuration. Each method returns the object, so they chain:

```python
from venom import Vite

(Vite.useHotFile('storage/vite.hot')              # where the dev server's address is written
     .useBuildDirectory('bundle')                  # public/bundle instead of public/build
     .useManifestFilename('assets.json')           # instead of manifest.json
     .withEntryPoints(['resources/js/app.js']))    # what a bare @vite() loads
```

> [!NOTE]
> Why the outer brackets? Python ends a statement at the end of a line, so a chain that runs over
> several lines is wrapped in `( ... )` to keep it one statement. On one line it needs none. See
> [Why Chains Are Wrapped in Brackets](/docs/{{version}}/routing#chains-in-brackets)

Change the same names in `vite.config.js`, so Vite writes where Venom reads.

| Method | What it answers |
| --- | --- |
| `Vite.isRunningHot()` | `True` while the dev server runs |
| `Vite.asset(path)` | The address of one file Vite handles |
| `Vite.manifestHash()` | A fingerprint that changes on every build, `None` while the dev server runs |
| `Vite.reactRefresh()` | What `@viteReactRefresh` writes |

<a name="deploying"></a>
## Deploying

Run `npm run build` wherever you prepare a release, and make sure `public/build` reaches the server. The server itself does not need Node: it only reads `public/build/manifest.json`. Because `public/build` is ignored by git, a deploy that pulls from git has to build on the server or copy the folder up. See [deployment](/docs/{{version}}/deployment).

<a name="disabling-vite-in-tests"></a>
## Disabling Vite in Tests

A test that renders a page with `@vite` would need a build. Call `withoutVite` and the directive writes nothing for the rest of that test:

```python
from venom.testing import TestCase


class HomeTest(TestCase):
    def test_the_home_page_loads(this):
        this.withoutVite()

        this.get('/').assertStatus(200)
```

To do it for every test, call it in `setUp` of your base test case.
