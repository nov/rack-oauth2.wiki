## Access Token Instance

If you obtain the instance via `client.access_token!` ([[Obtain Access Token|Client-Obtain-Token]]), you already has `Rack::OAuth2::AccessToken` instance.

Otherwise, you'll need instantiate it from stringified access token.

### Bearer Token

```ruby
access_token = Rack::OAuth2::AccessToken::Bearer.new(
  access_token: 'a105a71a4071f7faa3b...'
)
```

### MAC Token

Since MAC spec is dead before standardised, you won't need to use this type of tokens..

## OAuth2-authenticated HTTP Request

```ruby
access_token.get 'https://resource.server.example.com/me'
```

`access_token` delegates `get`, `post`, `put` and `delete` to `HTTPClient` instance.
Read `HTTPClient` documents for details.
https://github.com/nahi/httpclient