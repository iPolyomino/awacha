# [awacha](https://awacha.com/)

Share short plain-text notes between devices. Save a note from your terminal
and open the same URL on your phone, or use the demo on the homepage.

## Usage

Choose a unique note name and replace `foo` in the examples with it.
Posting to an existing name replaces the entire note.

**Never share secrets.** Anyone can read, replace, or delete a note without
signing in. HTTP traffic can also be read or modified in transit.

### Save, read, and delete a note

```console
$ curl -d "bar" awacha.com/foo
Created
$ curl awacha.com/foo
bar
$ curl -X DELETE awacha.com/foo
Deleted
$ curl awacha.com/foo
Not Found
```

### Send a link to your phone

Save a long URL as a note, then open `awacha.com/foo` on your phone to
read the link.

```bash
curl -d "https://github.com/iPolyomino/awacha" awacha.com/foo
```

### Share command output

Pipe the current date and time into curl. The `@-` tells curl to read
from standard input.

```bash
date | curl --data-binary @- awacha.com/foo
```

### Transfer a small text file

Keep notes under 2 KB. Longer notes may be cut off, and awacha adds a
newline when you read a note.

Upload a shopping list from `list.txt` on one device.

```bash
curl --data-binary @list.txt awacha.com/foo
```

On another device, save the note as `copy.txt` with curl or wget.

```bash
curl -o copy.txt awacha.com/foo
# or
wget -O copy.txt awacha.com/foo
```

## Local development

Run the server with Go 1.25.8 or later.

```bash
go run .
```

Open `http://localhost:8080` or replace `awacha.com` with `localhost:8080`
in the examples. Set `PORT` to use a different port.

The local server stores notes in memory and discards them when it stops.
No Google Cloud credentials or Datastore setup are required. On App Engine,
awacha uses Google Cloud Datastore.

Run the tests and static checks with:

```bash
go test ./...
go vet ./...
```

## License

[MIT](LICENSE)

## Copyright

© 2019-2026 [Hagi](https://github.com/iPolyomino)
