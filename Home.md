## Welcome to the source code of https://tlsr.ga.

## Note: I made another free URL shortener but it is better with meta tags and stuff. More about it in it's [wiki](https://github.com/KrishGarg/url-shortner-2/wiki).

This wiki will just be a quick guide for how to use the API. CORS is **not** set to `*` to prevent absolute possible spam. And yes I know spam is still possible, but it limits by not allowing browsers. API just has 2 routes, `/shorten` and `getlongurl`. Thinking about it now, I could have squeezed them in 1 endpoint using `GET` for `getlongurl` and `POST` for `shorten`, by eh.

Anyways, you can have a look at the quick documentation for the API routes [[here|API Routes]].
