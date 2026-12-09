# How these docs are written

These are the Venom docs, written to read like Laravel's (laravel.com/docs): one markdown
file per page, a page per feature, every feature shown with a working example.

## Page shape (copy exactly)

```markdown
# Routing

- [Basic Routing](#basic-routing)
    - [The Default Route Files](#the-default-route-files)
- [Route Parameters](#route-parameters)

<a name="basic-routing"></a>
## Basic Routing

Prose first, then the example.

```python
from venom import Route

Route.get('/greeting', lambda: 'Hello World')
```
```

- The title, then the table of contents as a nested list of links, then the sections.
- Every `##` and `###` heading has an `<a name="slug"></a>` line right above it, and the slug
  is the one in the table of contents.
- Callouts use GitHub's syntax: `> [!NOTE]`, `> [!WARNING]`.
- Code is fenced with its language: `python`, `shell`, `blade`, `ini` (for .env), `toml`.
- Console commands are written `venom migrate` (Venom's executable, Laravel's `php artisan`).
- Link to another page as `/docs/{{version}}/routing#route-parameters`; the site fills in the
  version.

## Voice

- Second person, present tense, short sentences, as Laravel's docs. Explain why, then how.
- Venom's API is camelCase with Laravel's names, and methods take `this`, not `self`.
- Where Venom differs from Laravel (Python syntax, `with Route.group():` blocks, `ctx`), say
  so plainly in a NOTE.
- Never use an em dash (the long dash) anywhere. Use a comma, a colon, parentheses or two
  sentences instead.
- Never mention AI, Claude or Anthropic.

## Accuracy (the most important rule)

Every class, method, argument, config key, command and option on a page must exist in the
source code. Read the source and the tests before writing about a feature; copy real
signatures. When something Laravel has is missing from Venom, leave it out, do not invent it.
Run the examples in your head against the code. If unsure, check with a quick Python snippet.
