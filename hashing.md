# Hashing

- [Introduction](#introduction)
- [Configuration](#configuration)
    - [Installing Bcrypt or Argon2](#installing-bcrypt-or-argon2)
    - [Hashing Options](#hashing-options)
- [Basic Usage](#basic-usage)
    - [Hashing Passwords](#hashing-passwords)
    - [Verifying That a Password Matches a Hash](#verifying-that-a-password-matches-a-hash)
    - [Determining if a Password Needs to be Rehashed](#determining-if-a-password-needs-to-be-rehashed)
    - [Inspecting a Hash](#inspecting-a-hash)
- [Switching Drivers](#switching-drivers)
- [Adding Custom Hashers](#adding-custom-hashers)
- [Hashing in Tests](#hashing-in-tests)

<a name="introduction"></a>
## Introduction

The `Hash` facade turns passwords into secure, one-way hashes and checks passwords against them.
The login scaffolding that `venom make:auth` generates already uses it, both when a user
registers and when they log in.

Venom ships three hashing drivers:

| Driver | Algorithm | Needs |
| --- | --- | --- |
| `pbkdf2` (default) | PBKDF2 with SHA-256, 600,000 iterations | Nothing: Python's standard library |
| `bcrypt` | Bcrypt, cost 12 | `pip install "venom-auth[bcrypt]"` |
| `argon2` | Argon2id | `pip install "venom-auth[argon2]"` |

All three are slow on purpose, and their "work factor" can be raised as hardware gets faster.
A slow hash makes brute forcing a stolen password table expensive.

> [!NOTE]
> Laravel defaults to bcrypt. Venom defaults to PBKDF2 because it is built into Python, so a new
> project hashes passwords safely with nothing extra installed. Switching to bcrypt or Argon2 is a
> one-line config change, and old hashes keep working (see [switching drivers](#switching-drivers)).

<a name="configuration"></a>
## Configuration

The default hashing driver is set in `config/hashing.py`, which `make:auth` writes:

```python
from venom import env

config = {
    # pbkdf2 needs nothing installed. bcrypt: pip install venom-auth[bcrypt]; argon2: pip install venom-auth[argon2]
    'driver': env('HASH_DRIVER', 'pbkdf2'),

    'pbkdf2': {'iterations': env('PBKDF2_ITERATIONS', 600000)},
    'bcrypt': {'rounds': env('BCRYPT_ROUNDS', 12)},
    'argon2': {'memory': 65536, 'threads': 1, 'time': 4},
}
```

So switching drivers is usually an `.env` change:

```ini
HASH_DRIVER=argon2
```

`driver` accepts `pbkdf2`, `bcrypt`, `argon2` and `argon2id` (another name for `argon2`). Without
a `config/hashing.py`, Venom hashes with `pbkdf2` at 600,000 iterations.

<a name="installing-bcrypt-or-argon2"></a>
### Installing Bcrypt or Argon2

The bcrypt and Argon2 drivers use well known packages, installed through venom-auth's extras:

```shell
pip install "venom-auth[bcrypt]"
pip install "venom-auth[argon2]"
```

If the package is missing when a hash is made, Venom raises an `ImportError` that names the
command to run.

<a name="hashing-options"></a>
### Hashing Options

Each driver reads its own block of `config/hashing.py`:

| Block | Key | Meaning | Default |
| --- | --- | --- | --- |
| `pbkdf2` | `iterations` | PBKDF2 rounds | `600000` |
| `bcrypt` | `rounds` | The bcrypt cost (each step doubles the work) | `12` |
| `argon2` | `memory` | Memory in KiB | `65536` |
| `argon2` | `time` | Iterations | `4` |
| `argon2` | `threads` | Parallelism | `1` |

The Argon2 block may also be named `argon`, as in Laravel's config.

<a name="basic-usage"></a>
## Basic Usage

<a name="hashing-passwords"></a>
### Hashing Passwords

Hash a password with `Hash.make`:

```python
from venom import Hash, ctx, redirect
from app.Http.Controllers.Controller import Controller


class PasswordController(Controller):
    def update(this, request: ctx.Request):
        # Validate the new password length...

        request.user().forceFill({
            'password': Hash.make(request.input('newPassword')),
        }).save()

        return redirect('/profile')
```

```python async
from venom import Hash, ctx, redirect
from app.Http.Controllers.Controller import Controller


class PasswordController(Controller):
    async def update(this, request: ctx.Request):
        # Validate the new password length...

        await request.user().forceFill({
            'password': await Hash.makeAsync(request.input('newPassword')),
        }).saveAsync()

        return redirect('/profile')
```

Every call makes a new, random salt, so hashing the same password twice gives two different
strings. Both still check against the original password.

The `bcrypt()` helper is Laravel's shortcut for the same thing. Despite its name it hashes with
the configured driver:

```python
from venom import bcrypt

hashed = bcrypt('plain-text-password')
```

<a name="adjusting-the-work-factor"></a>
#### Adjusting the Work Factor

Pass options as the second argument to change the work factor of one hash. Each driver reads its
own option names:

```python
# pbkdf2
hashed = Hash.make('password', {'iterations': 900000})

# bcrypt
hashed = Hash.make('password', {'rounds': 13})

# argon2
hashed = Hash.make('password', {'memory': 131072, 'time': 3, 'threads': 2})
```

Usually you leave these out and set the work factor once in `config/hashing.py`.

<a name="verifying-that-a-password-matches-a-hash"></a>
### Verifying That a Password Matches a Hash

`Hash.check` compares a plain password with a hash:

```python
if Hash.check('plain-text', hashedPassword):
    # The passwords match...
    pass
```

```python async
if await Hash.checkAsync('plain-text', hashedPassword):
    # The passwords match...
    pass
```

It returns `False` for a wrong password, an empty hash or `None`, and never raises for a hash
it cannot read. The comparison runs in constant time.

A common use is confirming the current password before a sensitive change:

```python
def destroy(this, request: ctx.Request):
    if not Hash.check(request.input('password'), request.user().password):
        return redirect().back().withErrors({'password': 'The password is incorrect.'})

    request.user().delete()
    return redirect('/')
```

<a name="determining-if-a-password-needs-to-be-rehashed"></a>
### Determining if a Password Needs to be Rehashed

`Hash.needsRehash` tells you whether a hash was made with different settings from the ones in
use now: another driver, or another work factor. Check it after a successful login and store a
fresh hash when it says so:

```python
if Hash.needsRehash(user.password):
    user.password = Hash.make(plainPassword)
    user.save()
```

```python async
if await Hash.needsRehashAsync(user.password):
    user.password = await Hash.makeAsync(plainPassword)
    await user.saveAsync()
```

You rarely need to write this. `Auth.attempt` does it for you: when the credentials are right and
the stored hash is outdated, it rehashes the password and saves the user before logging them in.
So raising the iterations in `config/hashing.py` upgrades every user's hash the next time they
log in.

`needsRehash` takes the same options as `make`, to compare against settings other than the
configured ones:

```python
Hash.needsRehash(user.password, {'iterations': 900000})
```

<a name="inspecting-a-hash"></a>
### Inspecting a Hash

`Hash.isHashed` tells a hash from a plain string. It recognizes the formats of every registered
driver:

```python
Hash.isHashed('secret')                  # False
Hash.isHashed(Hash.make('secret'))       # True
```

`Hash.info` names the algorithm that made a hash:

```python
Hash.info(user.password)                 # {'algoName': 'pbkdf2'}
```

PBKDF2 hashes look like this, with the salt and digest in base64:

```
$pbkdf2-sha256$600000$<salt>$<digest>
```

Bcrypt hashes start with `$2b$` (or `$2a$`, `$2y$`) and Argon2 hashes with `$argon2`.

<a name="switching-drivers"></a>
## Switching Drivers

`Hash.check` recognizes every driver's hash by its prefix, whatever the configured driver is. So
when you move from `pbkdf2` to `argon2`:

1. Existing users still log in: their PBKDF2 hashes are checked by the PBKDF2 driver.
2. `Hash.needsRehash` says `True` for those hashes, because they were not made by Argon2.
3. `Auth.attempt` rehashes them with Argon2 on the user's next successful login.

This also means a project imported from Laravel, whose users have `$2y$` bcrypt hashes, can log
those users in once the bcrypt extra is installed.

To use one driver for a single hash, ask for it by name:

```python
hashed = Hash.driver('bcrypt').make('password')

Hash.driver('argon2').needsRehash(hashed)
```

<a name="adding-custom-hashers"></a>
## Adding Custom Hashers

A hasher is a class with four methods. Register an instance with `Hash.extend`, then name it as
the `driver` in `config/hashing.py`:

```python
import hashlib
import hmac
import secrets

from venom import Hash
from venom_auth.hashing import Hasher


class ScryptHasher(Hasher):
    name = 'scrypt'
    PREFIX = '$scrypt$'

    def make(this, value, options=None):
        salt = secrets.token_hex(16)
        digest = hashlib.scrypt(value.encode(), salt=salt.encode(), n=2**14, r=8, p=1).hex()
        return f'{this.PREFIX}{salt}${digest}'

    def check(this, value, hashed):
        salt, digest = hashed[len(this.PREFIX):].split('$')
        actual = hashlib.scrypt(value.encode(), salt=salt.encode(), n=2**14, r=8, p=1).hex()
        return hmac.compare_digest(actual, digest)

    def needsRehash(this, hashed, options=None):
        return not this.owns(hashed)

    def owns(this, hashed):
        return isinstance(hashed, str) and hashed.startswith(this.PREFIX)


Hash.extend('scrypt', ScryptHasher())
```

`owns` is what lets `Hash.check` and `Hash.isHashed` recognize the hasher's strings, so give
each hasher a prefix no other hasher uses.

> [!NOTE]
> Reading `config/hashing.py` only records the driver's name; the driver is looked up when the
> first hash is made or checked. Call `Hash.extend` from a service provider's `register` or `boot`
> method and it is in place in time.

<a name="hashing-in-tests"></a>
## Hashing in Tests

Slow hashing is the point in production and a nuisance in a test suite. Lower the work factor for
tests, the way Laravel lowers bcrypt's rounds under PHPUnit:

```ini
PBKDF2_ITERATIONS=1000
BCRYPT_ROUNDS=4
```

Or configure the facade directly in a test setup:

```python
from venom import Hash

Hash.configure({'driver': 'pbkdf2', 'pbkdf2': {'iterations': 1000}})
```
