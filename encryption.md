# Encryption

- [Introduction](#introduction)
- [Configuration](#configuration)
    - [Gracefully Rotating Encryption Keys](#gracefully-rotating-encryption-keys)
    - [Choosing a Cipher](#choosing-a-cipher)
- [Using the Encrypter](#using-the-encrypter)
    - [Encrypting a Value](#encrypting-a-value)
    - [Decrypting a Value](#decrypting-a-value)
    - [Encrypting Strings](#encrypting-strings)
    - [The encrypt and decrypt Helpers](#the-encrypt-and-decrypt-helpers)
    - [Injecting the Encrypter](#injecting-the-encrypter)
    - [A Separate Encrypter](#a-separate-encrypter)
- [Sharing Encrypted Values With Laravel](#sharing-encrypted-values-with-laravel)

<a name="introduction"></a>
## Introduction

Venom's encryption services give you a simple interface for encrypting and decrypting text with
AES-256 and AES-128. Every value Venom encrypts is signed with a message authentication code (MAC),
so the value cannot be changed or tampered with once it is encrypted: a changed payload is refused
instead of decrypting to something else.

Use encryption for data that your application must read back later, such as an API token for a
third-party service, kept in the database. Passwords are different: they should never be readable
again, so store them with [hashing](/docs/{{version}}/hashing) instead.

Venom uses the same encrypter for the cookies your web routes send: see
[cookies and encryption](/docs/{{version}}/responses#cookie-encryption).

The AES itself comes from the [cryptography](https://cryptography.io) package, which
`venom-framework` installs for you. Python's standard library has no AES, and encryption code is the
one place where nobody should write their own primitives.

<a name="configuration"></a>
## Configuration

Before using Venom's encrypter, set the `key` option in your `config/app.py` file. It is read from the
`APP_KEY` environment variable. A new project gets one when `venom new` creates it; to make a new one,
run the `key:generate` command:

```shell
venom key:generate
```

The key is 32 random bytes, written as `base64:` followed by their base64 encoding. Without a key, or
with a key of the wrong length, encrypting raises an `EncryptException` that says to run
`key:generate`.

> [!WARNING]
> Changing `APP_KEY` makes everything encrypted under the old key unreadable, and signs every user out.
> Keep the old key in `APP_PREVIOUS_KEYS` while you rotate, as described below.

<a name="gracefully-rotating-encryption-keys"></a>
### Gracefully Rotating Encryption Keys

When you change the application's key, list the old keys, comma separated, in the
`APP_PREVIOUS_KEYS` environment variable:

```ini
APP_KEY="base64:J63qRTDLub5NuZvP+kb8YIorGS6qFYHKVo6u7179stY="
APP_PREVIOUS_KEYS="base64:2nLsGFGzyoae2ax3EF2Lyq/hH6QghBGLIq5uL+Gp8/w="
```

Venom always encrypts with the current key. When it decrypts, it tries the current key first and
then each previous key, so values encrypted before the change keep working. Once nothing encrypted
under an old key is left, remove it from the list.

You may also set the list in `config/app.py` as `'previous_keys': [...]`, which wins over the
environment variable.

<a name="choosing-a-cipher"></a>
### Choosing a Cipher

The `cipher` option in `config/app.py` picks the algorithm. The default is `AES-256-CBC`, the same as
Laravel's:

| Cipher | Key size | How the payload is protected |
|---|---|---|
| `AES-256-CBC` (default) | 32 bytes | HMAC-SHA256 over the IV and the value |
| `AES-128-CBC` | 16 bytes | HMAC-SHA256 over the IV and the value |
| `AES-256-GCM` | 32 bytes | GCM's own authentication tag |
| `AES-128-GCM` | 16 bytes | GCM's own authentication tag |

```python
# config/app.py
'cipher': 'AES-256-GCM',
```

`Crypt.generateKey('AES-128-CBC')` returns a new key of the right size for a cipher.

<a name="using-the-encrypter"></a>
## Using the Encrypter

<a name="encrypting-a-value"></a>
### Encrypting a Value

Encrypt a value with the `encrypt` method of the `Crypt` facade. The value may be anything that can be
written as JSON: a string, a number, a list or a dict. Every call uses a fresh random IV, so the same
value encrypts to a different string each time:

```python
from venom import Controller, Crypt, ctx, redirect


class DigitalOceanTokenController(Controller):
    def store(this, request: ctx.Request):
        request.user().fill({
            'token': Crypt.encryptString(request.input('token')),
        }).save()

        return redirect('/secrets')
```

```python
payload = Crypt.encrypt({'id': 7, 'scopes': ['read', 'write']})
```

<a name="decrypting-a-value"></a>
### Decrypting a Value

Decrypt with the `decrypt` method. If the value cannot be decrypted, because it was changed, was not
encrypted by this application, or the key is wrong, a `DecryptException` is raised:

```python
from venom import Crypt, DecryptException

try:
    data = Crypt.decrypt(payload)
except DecryptException:
    ...
```

<a name="encrypting-strings"></a>
### Encrypting Strings

`encrypt` writes the value as JSON first, so `decrypt` gives back the same type. To encrypt a string
as it is, use `encryptString` and `decryptString`:

```python
encrypted = Crypt.encryptString('Hello world.')

decrypted = Crypt.decryptString(encrypted)

# 'Hello world.'
```

`encrypt(value, serialize=False)` and `decrypt(payload, unserialize=False)` do the same.

<a name="the-encrypt-and-decrypt-helpers"></a>
### The encrypt and decrypt Helpers

The `encrypt` and `decrypt` helpers call the facade:

```python
from venom import decrypt, encrypt

secret = encrypt('my api token')

decrypt(secret)

# 'my api token'
```

<a name="injecting-the-encrypter"></a>
### Injecting the Encrypter

An action may ask for the facade by type with [`ctx.Crypt`](/docs/{{version}}/ctx#the-facade-types):

```python
from venom import Controller, ctx


class TokenController(Controller):
    def show(this, crypt: ctx.Crypt, request: ctx.Request):
        return {'token': crypt.decryptString(request.user().token)}
```

<a name="a-separate-encrypter"></a>
### A Separate Encrypter

To encrypt with a key other than the application's, for example one shared with another service,
make an `Encrypter` of your own:

```python
from venom import Crypt, Encrypter

key = Crypt.generateKey()                    # 'base64:...'
encrypter = Encrypter(key, 'AES-256-CBC', previousKeys=[])

payload = encrypter.encryptString('shared secret')
encrypter.decryptString(payload)
```

<a name="sharing-encrypted-values-with-laravel"></a>
## Sharing Encrypted Values With Laravel

Venom writes the same payload Laravel writes: base64 of a JSON object holding the `iv`, the `value`,
the `mac` and the GCM `tag`. A Laravel application and a Venom application that share an `APP_KEY`
and a cipher can therefore read each other's `encryptString` values. This makes it possible to move a
Laravel application to Venom one part at a time, with both reading the same encrypted columns.

`encrypt` (as opposed to `encryptString`) writes the value as JSON, where Laravel writes it with PHP's
`serialize`. Use `encryptString` and `decryptString` on both sides for values the two share.
