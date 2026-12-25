# Sphericon Go SDK

A Go client of Sphericon's external API (`/api`), generated from its OpenAPI document with ogen in
client-only mode.

Generated from Sphericon v0.21.0.

## Install

```sh
go get github.com/getsphericon/sphericon-sdk-go
```

## Connect

Create an API token in the workspace's **Settings → Developers** and keep it on the server:

```go
import sphericon "github.com/getsphericon/sphericon-sdk-go"

client, err := sphericon.NewClient(os.Getenv("SPHERICON_API_TOKEN"))
if err != nil {
    return err
}
token, err := client.MeGet(ctx)
```

The client calls `https://api.sphericon.app`. **If you host Sphericon yourself, give it your
instance's HTTPS API URL**: `/api` on the app's address, or the root of the API's own host if it has
one. Without it your requests, with the data in them, go to `api.sphericon.app`:

```go
client, err := sphericon.NewClient(token, sphericon.WithBaseURL("https://crm.example.com/api"))
```

Operations accept a context. Request and response types live in the module's `generated` package;
every method and type, with its doc comment, is in the module's reference on
[pkg.go.dev](https://pkg.go.dev/github.com/getsphericon/sphericon-sdk-go/generated).

Every request carries `Sphericon-Version`, the API version the client was generated against, so an
instance that upgrades does not change what your server is answered. `sphericon.WithClientOptions`
takes the options of the generated client: `generated.WithClient` sends the requests through an HTTP
client of your own (`http.DefaultClient` otherwise), `generated.WithRequestEditor` edits each
request before it is sent, and the header is set after every editor of yours. A request is checked
against the contract before it is sent, so a value the API would refuse fails without a round trip.

## Develop

`mise install` brings the tools, `mise run test` runs the checks and `mise run generate` writes
`generated/` again. An operation or a type that is wrong is reported to
[Sphericon](https://github.com/getsphericon/sphericon/issues), whose contract the client is generated
from.
