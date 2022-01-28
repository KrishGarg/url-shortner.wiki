## Note: I made another free URL shortener but it is better with meta tags and stuff. More about it in it's [wiki](https://github.com/KrishGarg/url-shortner-2/wiki).

1. `/api/shorten`: The route to shorten a long URL. <br />
   Method: `POST` <br />
   Content Type: `application/json` <br />
   Body Parameters:
   - `longURL` (`string`)(`required`): The URL to shorten.
   
   Response Type: `application/json`
   Response Body Parameters:
   - `shortURL` (`string`): The shortened code which can be used as `tlsr.ga/:shortURL`

---  

2. `/api/getlongurl`: The route to get the URL a shortened code is linked to. <br />
   Method: `POST` <br />
   Content Type: `application/json` <br />
   Body Parameters:
   - `shortURL` (`string`)(`required`): The shortened code. Just the code, not with the domain.
   
   Response Type: `application/json`
   Response Body Parameters:
   - `longURL` (`string`): The URL the shortened code was linked to.
   - `uses` (`number` or `integer`): The number of times the shortened code was used.

Shorten Example with REST Client (VSCode Extension)
```http
POST https://tlsr.ga/api/shorten
Content-Type: application/json

{
  "longURL": "https://www.youtube.com/watch?v=dQw4w9WgXcQ"
}
```