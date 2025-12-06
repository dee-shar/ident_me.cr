# ident_me.cr
Web-API for www.ident.me an service to find your public IPv4 and IPv6 addresses and associated geolocation, as well as information made available by your browser to the websites you visit

## Example
```cr
require "./ident_me"

ident_me = IdentMe.new
my_ip_info = ident_me.get_my_ip()
puts my_ip_info
```
