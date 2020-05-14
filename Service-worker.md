## What is service worker

A service worker is a client-side programmable proxy between your web app and the outside world. It gives you fine control over network requests. Like native apps they cache stuff first and than go to the network (This pattern is called offline first. ) so if you go offline you can still use the app that is cached.

The primary uses for service workers are to act as a caching agent, to handle network requests and to store content for offline use. and it can be used for Push Notifications.

Service workers are only available on secure origins served through TLS (Transport Layer Security: ecryption protocol to protect the communication between computers). using the HTTPS Protocol

Service workers depend on 2 APIs to work effectively- **Fetch**: retrieve content from the network, **Cache**: content storage for application data. This cache is independent from the browser cache

Service worker enables applications to control network requests, cache those requests to improve performance, to provide access to offline content. By caching asset will make the content load faster under different network conditions (like 3g or very very slow internet)

First type of caching is to pre-cache assets during installation. assets like HTML, CSS, images. you can cache when them install the service worker, when your  web app is first opened.

Second type of caching act as a fallback for offline access


### Register a service worker 

To install a service worker you need to start the process by registering it in page. This tells the browser where the service worekr file lives.

With the ```if``` statement it checks if the browser support it or not. 

```js
if ('serviceWorker' in navigator) {
    window.addEventListener('load', function() {
      navigator.serviceWorker.register('/sw.js').then(function(registration) {
        // Registration was successful
        console.log('ServiceWorker registration successful with scope: ', registration.scope);
      }, function(err) {
        // registration failed :(
        console.log('ServiceWorker registration failed: ', err);
      });
    });
  }
```
### Install a service worker 

For the install part you need to define a callback for the install event and select which 
files you want to cache. for this example you can cache your css file and you offline page.

```js
const CORE_CACHE = 1
const CORE_ASSETS = [
  '/',
  '/style.css',
'/script.js'


//install the SW
self.addEventListener('install', event => {
    event.waitUntil(
    caches.open(CORE_CACHE).then(function(cache) {
        return cache.addAll(CORE_ASSETS).then(() => self.skipWaiting());
    })
    )
})

```


### Activate
This fires once the old service worker is gone, and your new service worker is able to control clients
```js
self.addEventListener('activate', event => {
    console.log('Activated service worker!')
   ....

})
```
### Cache and return requests
Now the service worker is installed you wan to return one of your cache responses. 

After a service worker is installed and the user navigates to a different page or refreshes, the service worker will begin to receive fetch events,

```js
self.addEventListener('fetch', function(event) {
  event.respondWith(
    caches.match(event.request)
      .then(function(response) {
        // Cache hit - return response
        if (response) {
          return response;
        }
        return fetch(event.request);
      }
    )
  );
});
```

Here we've defined our ```fetch``` event and within ```event.respondWith()```, we pass in a promise from ```caches.match()```. This method looks at the request and finds any cached results from any of the caches your service worker created.


#### source

https://developers.google.com/web/fundamentals/primers/service-workers/lifecycle#top_of_page

https://nl.wikipedia.org/wiki/Transport_Layer_Security

[https://www.youtube.com/watch?v=jVfXiv03y5c](https://www.youtube.com/watch?v=jVfXiv03y5c)   
[https://www.youtube.com/watch?v=ksXwaWHCW6k](https://www.youtube.com/watch?v=ksXwaWHCW6k)

https://developers.google.com/web/updates/2015/03/push-notifications-on-the-open-web