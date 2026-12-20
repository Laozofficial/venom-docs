# File Storage

- [Introduction](#introduction)
- [Configuration](#configuration)
    - [The Local Driver](#the-local-driver)
    - [The Public Disk](#the-public-disk)
    - [Driver Prerequisites](#driver-prerequisites)
    - [Amazon S3 Compatible Filesystems](#amazon-s3-compatible-filesystems)
    - [FTP Driver Configuration](#ftp-driver-configuration)
    - [SFTP Driver Configuration](#sftp-driver-configuration)
    - [Scoped and Read-Only Filesystems](#scoped-and-read-only-filesystems)
- [Obtaining Disk Instances](#obtaining-disk-instances)
    - [On-Demand Disks](#on-demand-disks)
- [Retrieving Files](#retrieving-files)
    - [Downloading Files](#downloading-files)
    - [File URLs](#file-urls)
    - [Temporary URLs](#temporary-urls)
    - [File Metadata](#file-metadata)
    - [File Paths](#file-paths)
- [Storing Files](#storing-files)
    - [Prepending and Appending To Files](#prepending-appending-to-files)
    - [Copying and Moving Files](#copying-moving-files)
    - [Automatic Naming](#automatic-naming)
    - [File Uploads](#file-uploads)
    - [File Visibility](#file-visibility)
- [Deleting Files](#deleting-files)
- [Directories](#directories)
- [Errors](#errors)
- [Testing](#testing)
- [Custom Filesystems](#custom-filesystems)
- [Async](#async)

<a name="introduction"></a>
## Introduction

Venom gives you one API for working with files, whether they live in a folder on your server or in Amazon S3. The `Storage` facade reads and writes files on "disks", named storage locations configured in `config/filesystems.py`. Switching a disk from local storage to S3 is a configuration change: your code stays the same.

```python
from venom import Storage

Storage.put('reports/q4.txt', 'Revenue went up.')
Storage.get('reports/q4.txt')        # b'Revenue went up.'
```

```python async
from venom import Storage

await Storage.putAsync('reports/q4.txt', 'Revenue went up.')
await Storage.getAsync('reports/q4.txt')        # b'Revenue went up.'
```

The S3 driver speaks the S3 HTTP API directly and signs its own requests, so it needs no SDK, and it works with any S3 compatible service.

<a name="configuration"></a>
## Configuration

The filesystem configuration lives in `config/filesystems.py`. Each entry under `disks` is a named disk with a driver and its options. The `default` disk is the one the `Storage` facade uses when you don't name one:

```python
from venom import env

config = {
    # The disk Storage.put / Storage.get use when none is named.
    'default': env('FILESYSTEM_DISK', 'local'),
    'disks': {
        'local': {'driver': 'local', 'root': 'storage/app/private', 'serve': True, 'throw': False},
        'public': {'driver': 'local', 'root': 'storage/app/public', 'url': env('APP_URL', 'http://localhost:8000') + '/storage',
                   'visibility': 'public', 'serve': True, 'throw': False},
        's3': {'driver': 's3', 'key': env('AWS_ACCESS_KEY_ID'), 'secret': env('AWS_SECRET_ACCESS_KEY'),
               'region': env('AWS_DEFAULT_REGION', 'us-east-1'), 'bucket': env('AWS_BUCKET'), 'url': env('AWS_URL'),
               'endpoint': env('AWS_ENDPOINT'), 'use_path_style_endpoint': False, 'throw': False},
    },
    # `venom storage:link` creates these links, so files on the public disk are reachable from the web.
    'links': {'public/storage': 'storage/app/public'},
}
```

You may configure as many disks as you like, and several disks may use the same driver. A project without `config/filesystems.py` gets these same three disks.

Add a `cloud` key to name the disk `Storage.cloud()` returns; it defaults to `s3`.

<a name="the-local-driver"></a>
### The Local Driver

A `local` disk is a folder on this machine. Its `root` is relative to the project unless you give an absolute path. Every path you pass is relative to the root, so with the default configuration this writes `storage/app/private/example.txt`:

```python
Storage.disk('local').put('example.txt', 'Contents')
```

A path may never climb out of the root: `Storage.get('../.env')` raises a `ValueError`.

<a name="the-public-disk"></a>
### The Public Disk

The `public` disk is meant for files that should be reachable from the web, such as user avatars. It stores them in `storage/app/public`.

To make them reachable, create a link from `public/storage` to `storage/app/public` with the `storage:link` command:

```shell
venom storage:link
```

On Windows, where creating a symbolic link may need extra rights, Venom creates a directory junction instead, which works the same for serving files.

Once the link exists, build a URL to a file with the `url` method:

```python
url = Storage.disk('public').url('avatars/1.png')   # http://localhost:8000/storage/avatars/1.png
```

You can configure more links in the `links` dict of `config/filesystems.py`. The key is the link, the value is the folder it points to:

```python
'links': {
    'public/storage': 'storage/app/public',
    'public/images': 'storage/app/images',
},
```

`storage:link` refuses to touch a link that already exists; pass `--force` to recreate it. `storage:unlink` removes the configured links without touching the files they point to:

```shell
venom storage:link --force
venom storage:unlink
```

> [!NOTE]
> During development you may not need the link at all. A local disk with `'serve': True` and a `url` is served by the application itself at the path of that URL, so `venom serve` answers `/storage/avatars/1.png` from the public disk out of the box. In production, let your web server serve `public/storage` through the link.

<a name="driver-prerequisites"></a>
### Driver Prerequisites

The S3 driver needs no extra package. Fill in the credentials in your `.env` file:

```ini
AWS_ACCESS_KEY_ID=your-key-id
AWS_SECRET_ACCESS_KEY=your-secret
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=your-bucket
AWS_USE_PATH_STYLE_ENDPOINT=false
```

The `s3` disk accepts these options:

| Option | Meaning |
|---|---|
| `key`, `secret` | the access key and secret |
| `token` | a session token, for temporary credentials |
| `region` | the bucket's region, `us-east-1` by default |
| `bucket` | the bucket name |
| `root` | a prefix put in front of every path, so the disk lives in a "folder" of the bucket |
| `url` | the base of the URLs `url()` builds, such as a CDN in front of the bucket |
| `endpoint` | the service's address, for S3 compatible services |
| `use_path_style_endpoint` | address the bucket in the path (`endpoint/bucket/key`) rather than the host name |
| `visibility` | `public` or `private`, the default visibility of new files |
| `throw` | raise an exception when an operation fails, see [errors](#errors) |

<a name="amazon-s3-compatible-filesystems"></a>
### Amazon S3 Compatible Filesystems

Many storage services speak the S3 API: MinIO, Cloudflare R2, DigitalOcean Spaces and others. Point the disk at the service with `endpoint`. Most self-hosted services, MinIO among them, also need path style addressing:

```python
'minio': {
    'driver': 's3',
    'key': env('MINIO_KEY'),
    'secret': env('MINIO_SECRET'),
    'region': 'us-east-1',
    'bucket': env('MINIO_BUCKET'),
    'endpoint': 'http://localhost:9000',
    'use_path_style_endpoint': True,
    'url': 'http://localhost:9000/' + str(env('MINIO_BUCKET')),
},
```

<a name="ftp-driver-configuration"></a>
### FTP Driver Configuration

The `ftp` driver uses Python's standard library, so it needs no extra package. Add a disk for it to `config/filesystems.py`:

```python
'ftp': {
    'driver': 'ftp',
    'host': env('FTP_HOST'),
    'username': env('FTP_USERNAME'),
    'password': env('FTP_PASSWORD'),

    # Optional FTP Settings...
    # 'port': 21,
    # 'root': '/uploads',
    # 'passive': True,
    # 'ssl': False,
    # 'timeout': 30,
},
```

`ssl` connects over FTPS (FTP over TLS), `passive` turns passive mode on or off, and `root` is the folder on the server every path is relative to. The disk opens one connection the first time it is used and keeps it; `disconnect()` closes it.

<a name="sftp-driver-configuration"></a>
### SFTP Driver Configuration

The `sftp` driver talks SSH through the `paramiko` package. Install it with the `sftp` extra:

```shell
pip install "venom-framework[sftp]"
```

Then add a disk for it. It authenticates with a password, a private key, or both:

```python
'sftp': {
    'driver': 'sftp',
    'host': env('SFTP_HOST'),

    # Settings for basic authentication...
    'username': env('SFTP_USERNAME'),
    'password': env('SFTP_PASSWORD'),

    # Settings for SSH key based authentication...
    'privateKey': env('SFTP_PRIVATE_KEY'),
    'passphrase': env('SFTP_PASSPHRASE'),

    # Optional SFTP Settings...
    # 'port': 22,
    # 'root': '/var/www',
    # 'permissions': {'file': {'public': 0o644, 'private': 0o600}},
},
```

`privateKey` is either the path to a key file or the key itself; Ed25519, ECDSA and RSA keys are accepted. `permissions` sets the file mode each [visibility](#file-visibility) gives a file; without it, public files get `0o644` and private ones `0o600`. `paramiko` is imported the first time the disk is used, so an application that never touches the disk does not need it.

<a name="scoped-and-read-only-filesystems"></a>
### Scoped and Read-Only Filesystems

A scoped disk is another disk with every path placed under a prefix. Use it to give one part of your application its own corner of a shared disk. Name the disk it scopes with `disk`, and the folder with `prefix`:

```python
'avatars': {
    'driver': 'scoped',
    'disk': 's3',
    'prefix': 'path/to/avatars',
},
```

Writing `1.png` to the `avatars` disk writes `path/to/avatars/1.png` on the `s3` disk, and listing the `avatars` disk returns paths without the prefix:

```python
Storage.disk('avatars').put('1.png', content)

Storage.disk('avatars').files()  # ['1.png']
```

A read-only disk lets you read files but refuses every change. Add `'read-only': True` to any disk:

```python
'archive': {
    'driver': 'local',
    'root': 'storage/app/archive',
    'read-only': True,
},
```

On a read-only disk, `put`, `delete`, `copy`, `move`, `setVisibility`, `makeDirectory` and `deleteDirectory` change nothing and return `False`. With `'throw': True` they raise an `UnableToWriteFile` exception instead.

Both work with [on-demand disks](#on-demand-disks) too:

```python
disk = Storage.build({'driver': 'scoped', 'disk': 'local', 'prefix': 'tenants/7'})
```

<a name="obtaining-disk-instances"></a>
## Obtaining Disk Instances

Methods called on the `Storage` facade go to the default disk. `Storage.disk(name)` returns a particular disk, and every method on this page works on it the same way:

```python
from venom import Storage

Storage.put('avatars/1', content)

Storage.disk('s3').put('avatars/1', content)
```

`Storage.cloud()` returns the disk named by the `cloud` key of the configuration.

<a name="on-demand-disks"></a>
### On-Demand Disks

Sometimes you need a disk that is not in the configuration file. `Storage.build` creates one from a dict of options. Given just a string, it builds a local disk rooted at that folder:

```python
disk = Storage.build({
    'driver': 'local',
    'root': '/path/to/root',
})

disk.put('image.jpg', content)

exports = Storage.build('/var/exports')
```

<a name="retrieving-files"></a>
## Retrieving Files

`get` returns the contents of a file as bytes. It returns `None` when the file does not exist, unless the disk is configured to [throw](#errors):

```python
contents = Storage.get('file.jpg')
```

```python async
contents = await Storage.getAsync('file.jpg')
```

`getString` decodes the contents as text (UTF-8 unless you name another encoding), and `json` parses a JSON file:

```python
notes = Storage.getString('notes.txt')

orders = Storage.json('orders.json')
```

`readStream` returns a file-like object over the contents, for code that wants to `read()`:

```python
stream = Storage.readStream('export.csv')
```

```python async
stream = await Storage.readStreamAsync('export.csv')
```

`exists` tells you whether a file or folder is there, and `missing` whether it is not:

```python
if Storage.disk('s3').exists('file.jpg'):
    ...

if Storage.disk('s3').missing('file.jpg'):
    ...
```

```python async
if await Storage.disk('s3').existsAsync('file.jpg'):
    ...

if await Storage.disk('s3').missingAsync('file.jpg'):
    ...
```

`fileExists` and `directoryExists` are the stricter checks, and `fileMissing` and `directoryMissing` their opposites.

<a name="downloading-files"></a>
### Downloading Files

`download` returns a response that makes the browser save the file. The second argument is the file name the user sees, the third any extra headers:

```python
from venom import Storage

def show(this, request):
    return Storage.download('invoices/2024-01.pdf')

def export(this, request):
    return Storage.download('exports/report.csv', 'report.csv', {'Cache-Control': 'no-store'})
```

`response` returns the file to display in the browser (`Content-Disposition: inline`) instead. Both set the content type from the file name, and both answer 404 when the file does not exist:

```python
return Storage.disk('public').response('photos/beach.jpg')
```

<a name="file-urls"></a>
### File URLs

`url` builds the URL for a file. On a disk with a `url` option, it is that URL followed by the path. A local disk without one gets a `/storage/...` path, and an S3 disk without one gets the object's address in the bucket:

```python
url = Storage.url('file.jpg')

Storage.disk('public').url('avatars/1.png')   # http://localhost:8000/storage/avatars/1.png
Storage.disk('s3').url('avatars/1.png')       # https://s3.us-east-1.amazonaws.com/...
```

> [!WARNING]
> A URL only works when something serves the file there. For the local driver that is the `storage:link` link or the `serve` option; for S3 it is the bucket's own access policy. Files on the `local` disk are private, so don't hand out URLs to them.

<a name="temporary-urls"></a>
### Temporary URLs

On an S3 disk, `temporaryUrl` creates a presigned URL that works until the given time, even for a private file. The expiration may be a number of seconds, a `timedelta` or a `datetime`, up to seven days:

```python
import datetime as dt
from venom import Storage, now

url = Storage.disk('s3').temporaryUrl('invoices/7.pdf', now().addMinutes(5))

url = Storage.disk('s3').temporaryUrl('invoices/7.pdf', dt.timedelta(hours=1))
```

A third argument sets response headers S3 sends with the file. Give their S3 query names:

```python
url = Storage.disk('s3').temporaryUrl('invoices/7.pdf', 300, {
    'response-content-type': 'application/pdf',
    'response-content-disposition': 'attachment; filename=invoice.pdf',
})
```

`providesTemporaryUrls()` tells you whether a disk can make them. A local disk can when its configuration has a `temporary_url` function, which receives the path, the expiration and the options and returns the URL:

```python
'local': {
    'driver': 'local',
    'root': 'storage/app/private',
    'temporary_url': lambda path, expiration, options: f'/files/{path}?expires={expiration}',
},
```

<a name="file-metadata"></a>
### File Metadata

Besides reading and writing, the disks can tell you about files. `size` returns the size in bytes and `lastModified` the UNIX timestamp of the last change:

```python
from venom import Storage

size = Storage.size('file.jpg')

time = Storage.lastModified('file.jpg')
```

`mimeType` guesses the MIME type from the file name, and `checksum` hashes the contents (MD5 unless you name another algorithm Python's `hashlib` knows):

```python
mime = Storage.mimeType('file.jpg')          # 'image/jpeg'

hash = Storage.checksum('file.jpg')
hash = Storage.checksum('file.jpg', 'sha256')
```

<a name="file-paths"></a>
### File Paths

`path` returns the absolute path of a file on a local disk:

```python
path = Storage.path('file.jpg')
```

Disks that are not on this machine, such as S3, have no local path and raise an error.

<a name="storing-files"></a>
## Storing Files

`put` stores contents on a disk. The contents may be bytes, a string, a file object, a `Path`, or a function that returns one of those. `put` returns `True` on success:

```python
from pathlib import Path
from venom import Storage

Storage.put('file.jpg', contents)

Storage.put('notes.txt', 'Remember the milk')

Storage.put('copy.pdf', Path('/tmp/upload.pdf'))

with open('/tmp/big.csv', 'rb') as handle:
    Storage.put('imports/big.csv', handle)
```

```python async
from pathlib import Path
from venom import Storage

await Storage.putAsync('file.jpg', contents)

await Storage.putAsync('notes.txt', 'Remember the milk')

await Storage.putAsync('copy.pdf', Path('/tmp/upload.pdf'))

with open('/tmp/big.csv', 'rb') as handle:
    await Storage.putAsync('imports/big.csv', handle)
```

Missing folders are created for you. `writeStream` is a synonym that reads from a file object.

<a name="prepending-appending-to-files"></a>
### Prepending and Appending To Files

`prepend` and `append` add text to the start or the end of a file. A newline separates the new text from the old unless you pass another separator, and a missing file is created:

```python
Storage.prepend('file.log', 'Prepended Text')

Storage.append('file.log', 'Appended Text')

Storage.append('data.csv', '7,Ada,ada@example.com', separator='\r\n')
```

```python async
await Storage.prependAsync('file.log', 'Prepended Text')

await Storage.appendAsync('file.log', 'Appended Text')

await Storage.appendAsync('data.csv', '7,Ada,ada@example.com', separator='\r\n')
```

<a name="copying-moving-files"></a>
### Copying and Moving Files

`copy` copies a file to a new place on the same disk, and `move` renames or moves it:

```python
Storage.copy('old/file.jpg', 'new/file.jpg')

Storage.move('old/file.jpg', 'new/file.jpg')
```

Both return `False` when the source does not exist.

<a name="automatic-naming"></a>
### Automatic Naming

Often you want to store a file under a unique name. `putFile` takes a folder and a file and stores the file there under a random name that keeps its extension. It returns the path it chose, so you can save it in the database:

```python
from pathlib import Path

# A unique name, like photos/3f2c...9a.jpg
path = Storage.putFile('photos', Path('/tmp/photo.jpg'))

# The name you choose
path = Storage.putFileAs('photos', Path('/tmp/photo.jpg'), 'photo.jpg')
```

```python async
from pathlib import Path

# A unique name, like photos/3f2c...9a.jpg
path = await Storage.putFileAsync('photos', Path('/tmp/photo.jpg'))

# The name you choose
path = await Storage.putFileAsAsync('photos', Path('/tmp/photo.jpg'), 'photo.jpg')
```

Both accept visibility as a last argument:

```python
Storage.putFile('photos', Path('/tmp/photo.jpg'), 'public')
```

<a name="file-uploads"></a>
### File Uploads

In web applications, the most common use of storage is keeping files users upload: photos, documents, avatars. Calling `store` on an uploaded file saves it under a unique name in the given folder and returns the path:

```python
from venom import Controller, ctx


class UserAvatarController(Controller):
    def update(this, request: ctx.Request):
        path = request.file('avatar').store('avatars')

        return {'path': path}
```

```python async
from venom import Controller, ctx


class UserAvatarController(Controller):
    async def update(this, request: ctx.Request):
        path = await request.file('avatar').storeAsync('avatars')

        return {'path': path}
```

The unique name is a random hex string with the extension worked out from the file's contents, so `avatars/1e0a...c4.png` for a PNG whatever the user called it.

The file is stored on the default disk. Name another disk as the second argument:

```python
path = request.file('avatar').store('avatars', 's3')
```

To choose the file name, use `storeAs`, which takes the folder, the name and the disk:

```python
path = request.file('avatar').storeAs('avatars', f'{request.user().id}.png', 'public')
```

The second argument may also be a dict of options, with the disk under `disk` and the [visibility](#file-visibility) under `visibility`:

```python
path = request.file('avatar').store('avatars', {'disk': 's3', 'visibility': 'public'})
```

`storePublicly` and `storePubliclyAs` store the file with public visibility:

```python
path = request.file('avatar').storePublicly('avatars', 's3')

path = request.file('avatar').storePubliclyAs('avatars', 'me.png', 's3')
```

```python async
path = await request.file('avatar').storePubliclyAsync('avatars', 's3')

path = await request.file('avatar').storePubliclyAsAsync('avatars', 'me.png', 's3')
```

Since a disk's `put` recognises an uploaded file, these are equivalent ways to store one:

```python
path = Storage.disk('public').putFile('avatars', request.file('avatar'))

path = Storage.disk('public').putFileAs('avatars', request.file('avatar'), 'me.png')

path = Storage.disk('public').put('avatars', request.file('avatar'))   # a folder and an upload: a unique name
```

```python async
path = await Storage.disk('public').putFileAsync('avatars', request.file('avatar'))

path = await Storage.disk('public').putFileAsAsync('avatars', request.file('avatar'), 'me.png')

path = await Storage.disk('public').putAsync('avatars', request.file('avatar'))   # a folder and an upload: a unique name
```

The uploaded file can tell you about itself before you store it:

```python
file = request.file('avatar')

name = file.getClientOriginalName()        # what the user's computer called it
extension = file.extension()               # worked out from the contents
size = file.getSize()                      # in bytes
mime = file.getMimeType()
```

> [!WARNING]
> `getClientOriginalName()` and `getClientOriginalExtension()` come from the user and may be anything. Use `hashName()` and `extension()`, which do not trust the user's input, to build file names.

Validate uploads before you store them; see the `file`, `image`, `mimes` and `max` rules in the [validation documentation](/docs/{{version}}/validation).

<a name="file-visibility"></a>
### File Visibility

A file is either `public` or `private`. Public files are meant to be readable by anyone. Set the visibility when you write the file, as a string or in an options dict:

```python
Storage.put('file.jpg', contents, 'public')

Storage.put('file.jpg', contents, {'visibility': 'public'})
```

Read and change it later with `getVisibility` and `setVisibility`:

```python
visibility = Storage.getVisibility('file.jpg')

Storage.setVisibility('file.jpg', 'public')
```

On S3, public means a `public-read` ACL. On a local disk it means file permissions, `0o644` for public files and `0o600` for private ones (`0o755` and `0o700` for folders). Change those numbers with the disk's `permissions` option:

```python
'local': {
    'driver': 'local',
    'root': 'storage/app/private',
    'permissions': {
        'file': {'public': 0o644, 'private': 0o600},
        'dir': {'public': 0o755, 'private': 0o700},
    },
},
```

> [!NOTE]
> Windows has no Unix permissions, so a local disk on Windows reports every file with the disk's default `visibility` and `setVisibility` changes nothing.

<a name="deleting-files"></a>
## Deleting Files

`delete` removes one file or a list of files. It returns `False` if any of them could not be deleted:

```python
Storage.delete('file.jpg')

Storage.delete(['file.jpg', 'file2.jpg'])

Storage.disk('s3').delete('path/file.jpg')
```

```python async
await Storage.deleteAsync('file.jpg')

await Storage.deleteAsync(['file.jpg', 'file2.jpg'])

await Storage.disk('s3').deleteAsync('path/file.jpg')
```

<a name="directories"></a>
## Directories

`files` lists the files in a folder, as paths relative to the disk's root. `allFiles` includes the files of every subfolder:

```python
files = Storage.files('photos')

files = Storage.allFiles('photos')
```

`directories` and `allDirectories` list folders the same way:

```python
directories = Storage.directories('photos')

directories = Storage.allDirectories('photos')
```

Call any of them with no folder to list from the root of the disk.

`makeDirectory` creates a folder, with any missing parents, and `deleteDirectory` removes a folder and everything in it:

```python
Storage.makeDirectory('photos/2024')

Storage.deleteDirectory('photos/2024')
```

<a name="errors"></a>
## Errors

By default a failed operation does not raise: `get` returns `None` for a missing file and `put` returns `False` when the write fails. Set `'throw': True` on a disk to raise instead. A missing file then raises `FileNotFoundException`, and a failed write `UnableToWriteFile`, both from `venom.storage`:

```python
from venom import Storage
from venom.storage import FileNotFoundException

try:
    report = Storage.disk('reports').get('2024/q4.pdf')
except FileNotFoundException:
    abort(404)
```

```python async
from venom import Storage
from venom.storage import FileNotFoundException

try:
    report = await Storage.disk('reports').getAsync('2024/q4.pdf')
except FileNotFoundException:
    abort(404)
```

<a name="testing"></a>
## Testing

`Storage.fake` replaces a disk with a fresh local disk in `storage/framework/testing/disks/<name>`, emptied every time you call it. Your code keeps calling `Storage.disk('photos')` and writes go to the fake. Then the disk's assertions check what happened:

```python
from venom import Storage
from venom.testing import TestCase


class AlbumTest(TestCase):
    def test_albums_can_be_uploaded(this):
        Storage.fake('photos')

        response = this.post('/photos', files={
            'photos[]': ('photo1.jpg', b'...', 'image/jpeg'),
        })

        # Assert one or more files were stored...
        Storage.disk('photos').assertExists('photo1.jpg')
        Storage.disk('photos').assertExists(['photo1.jpg', 'photo2.jpg'])

        # Assert a file was stored with the expected contents...
        Storage.disk('photos').assertExists('notes.txt', 'Hello')

        # Assert one or more files were not stored...
        Storage.disk('photos').assertMissing('missing.jpg')
        Storage.disk('photos').assertMissing(['missing.jpg', 'non-existing.jpg'])

        # Assert that the number of files in a given directory matches the expected count...
        Storage.disk('photos').assertCount('/wallpapers', 2)

        # Assert that a given directory exists, and that it is empty...
        Storage.disk('photos').assertDirectoryExists('/wallpapers')
        Storage.disk('photos').assertDirectoryEmpty('/wallpapers')
```

Each assertion returns the disk, so they chain:

```python
Storage.disk('photos').assertExists('a/one.jpg').assertMissing('a/three.jpg').assertCount('a', 2)
```

Call `Storage.fake()` with no name to fake the default disk. `Storage.persistentFake(name)` gives you the same fake without emptying it first, and `Storage.restore()` puts the real disks back.

The assertions exist on every disk, not only on fakes, so you can also use them against a real local disk in a test.

<a name="custom-filesystems"></a>
## Custom Filesystems

To store files somewhere Venom has no driver for, write a disk class and register it with `Storage.extend`. A disk extends `Disk` from `venom.storage` and implements the basic operations; everything else (`getString`, `json`, `putFile`, `append`, `move`, `assertExists`, ...) is built on top of them:

```python
from venom.storage import Disk


class DropboxDisk(Disk):
    def __init__(this, config):
        super().__init__(config)
        this.client = DropboxClient(config['authorization_token'])

    def exists(this, path):
        return this.client.exists(path)

    def directoryExists(this, path):
        return this.client.isFolder(path)

    def get(this, path):
        return this.client.download(path)          # bytes, or None when missing

    def write(this, path, data, options):
        this.client.upload(path, data)
        return True

    def deleteOne(this, path):
        return this.client.delete(path)

    def size(this, path):
        return this.client.metadata(path).size

    def lastModified(this, path):
        return this.client.metadata(path).modified

    def files(this, directory='', recursive=False):
        return this.client.listFiles(directory, recursive)

    def directories(this, directory='', recursive=False):
        return this.client.listFolders(directory, recursive)

    def makeDirectory(this, path):
        return this.client.createFolder(path)

    def deleteDirectory(this, directory):
        return this.client.deleteFolder(directory)
```

Register the driver in a service provider's `boot` method. The creator receives the disk's configuration and its name:

```python
from venom import ServiceProvider, Storage, public
from app.Filesystems import DropboxDisk


class AppServiceProvider(ServiceProvider):
    @public
    def boot(this):
        Storage.extend('dropbox', lambda config, name: DropboxDisk(config))
```

Then use the driver in `config/filesystems.py`:

```python
'dropbox': {
    'driver': 'dropbox',
    'authorization_token': env('DROPBOX_TOKEN'),
},
```

Override `url`, `temporaryUrl` and `providesTemporaryUrls`, or `getVisibility` and `setVisibility`, when your service supports them. `Storage.set(name, disk)` registers a disk instance you built yourself under a name.

<a name="async"></a>
## Async

Every disk method that touches storage has an `Async` twin for `async def` code: `putAsync`, `getAsync`, `getStringAsync`, `jsonAsync`, `existsAsync`, `missingAsync`, `sizeAsync`, `lastModifiedAsync`, `checksumAsync`, `putFileAsync`, `putFileAsAsync`, `prependAsync`, `appendAsync`, `deleteAsync`, `copyAsync`, `moveAsync`, `filesAsync`, `allFilesAsync`, `directoriesAsync`, `makeDirectoryAsync`, `deleteDirectoryAsync` and more. They take the same arguments and return the same values:

```python
from venom import Storage

await Storage.putAsync('reports/q4.txt', report)
contents = await Storage.getAsync('reports/q4.txt')
await Storage.disk('s3').putAsync('avatars/1.png', avatar, 'public')
files = await Storage.disk('s3').filesAsync('avatars')
```

An uploaded file is stored the same way, with `storeAsync`, `storeAsAsync`, `storePubliclyAsync` and `storePubliclyAsAsync`:

```python
path = await request.file('avatar').storeAsync('avatars', 's3')
```

A `local` disk reads and writes file contents through `aiofiles`. The `s3`, `ftp`, `sftp` and `scoped` disks, and disks of your own, run the sync method on a worker thread, so the event loop keeps serving other requests. `Storage.fake()` gives a local disk, so async code under test works the same way.

> [!NOTE]
> A local disk needs the `aiofiles` package for async calls, which `venom install:async` installs. Without it, an async call on a local disk raises `AsyncNotInstalled`, naming the package. See [Async](/docs/{{version}}/async).
