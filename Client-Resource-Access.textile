h1. Client - Resource Access

```ruby
# Resource Request
access_token.get 'https://resource.server.example.com/me'
```

`access_token` delegates `get`, `post`, `put` and `delete` to `HTTPClient` instance.
Read `HTTPClient` documents for details.
https://github.com/nahi/httpclient
