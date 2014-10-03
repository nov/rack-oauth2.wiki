## Code Flow (Code Grant)

```ruby
# Authorization Request
authorization_uri = client.authorization_uri(:scope => :user_about_me)
`open "#{authorization_uri}"`

# Authorization Response
puts "# Authorization Code"
code = gets.strip

# Token Request
client.authorization_code = code
client.access_token! # => Rack::OAuth2::AccessToken::Bearer (or other Rack::OAuth2::AccessTokens subclass)
```