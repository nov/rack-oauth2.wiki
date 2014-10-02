h1. Client - Authorization - Code Flow

```ruby
authorization_uri = client.authorization_uri(:scope => :user_about_me)
`open "#{authorization_uri}"`

# Token Request
puts "# Authorization Code"
code = gets.strip
client.authorization_code = code
access_token = client.access_token!
```