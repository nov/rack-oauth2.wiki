## as OAuth Client

* [[Setup Client|Client-Init]]
* [[Obtain Access Token|Client-Obtain-Token]]
* [[Access to Protected Resource|Client-Resource-Access]]

## as OAuth Server

TODO:

## Debugging

Call `Rack::OAuth2.debug!`, then you'll see all HTTP requests after that line in the log.

In Rails, you'll need to set `Rack::OAuth2.logger = Rails.logger`.

```ruby
Rack::OAuth2.debug!
Rack::OAuth2.logger = Rails.logger
```