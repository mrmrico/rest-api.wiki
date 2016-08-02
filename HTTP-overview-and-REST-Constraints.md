#HTTP
This is the medium that underlies the entire web. Since it is understood by most clients out there, this is the foundation the web is built on. It is a well understood protocol that is both simple and powerful.

REST is not a standard. Although there are concepts as to what is RESTful, there are no *formal* requirements. Essentially, REST is a generally agreed upon set of principles or constraints.

##SOAP vs HTTP
###Analogy
SOAP is like a mortgage. It requires a lot of documentation up front, requires a detailed process for any scenarios laid out to resolve any sort of error situations or circumstances as they come up.

REST is like borrowing some money from a friend. Its not written down and there are no hard and fast requirements. The agreement to pay your friend back is implicit, and you can pay them back in a variety of ways.

##HTTP headers
###Response Codes
200 OK - usually used in web browsing, the rest mainly used for API's
201 Created - resource has been successfully created
202 Accepted - for example, used to inform user media is queued for processing, but not processed yet
204 No Content - primarily used when you delete a resource

The 300 series is used when a resource has moved
301 Moved Permanently
301 Moved Temporarily

400 error that signifies that authentication is required, does not say whether process would have worked
403 error, action was understood but explicitly failed
404 error, resource not found

###Content-Type
* text/HTML for webpages
* JSON and XML for API's
  - application/JSON
  - text/XML

**Note**: there are various additional headers that can be used to convey more info, such as an API's max rate limit (how many requests are available and when they reset). There are entirely optional.

# REST Constraints
###I. API should be designed to be used in client-server architecture.
Client-server example: web browser and web server
- server should host the data and some business logic
- client retrieves the data and interacts with it in some way
- **Benefit** is that it allows each side to change independently of one another. This lends itself to scalability and reliability since components can be scaled, expanded, and replaced.

##II. The API should be **stateless**
- this allows each and every request to stand on its own, and to be processed independently of one another. 
- In the real wold, this implies sending credentials with each and every request because we can't count on the log-on request getting there before the others
- **The ability to process requests in any order is a huge strength for an API. Since requests are independent, you can simply add servers as load starts to grow beyond original capacity.**
  - this works for errors to, since a failure for one request will not mean all other requests will to. This makes the systems fault tolerant, that is, more stable and reliable in case of error.

##III. Cache-ability
- Requires that each message includes identifying information whether or not its cacheable. 
- **Benefit**: well planned cacheing improves network performance and app usage by reducing, and in some cases, eliminating requests. *The fastest request is the one you do not have to perform*
- The concept of *idempotency* which is the idea that you can make multiple requests for the same resource and get the same result as the first one.
- GET PUT DELETE are idempotent, since underlying system should not change in subsequent requests, or 'safe'
  * *safe* means if a given HTTP method is invoked, the resource state on the server remains unchanged
- POST is used to create new resources and/or change the status of existing resources and is not considered cacheable
  * for example, POSTING multiple times will create multiple new entries, getting different results each time

###**Etags**###
- etags serve as a signaling layer for cacheing, not a cacheing mechanism itself
- etags will inform the cache on what is cacheable and what is not, but you will still need a cacheing tool, such as Varnish, Memcached, etc.
- the way they work:
  * for each req, an etag is generated to go along with the content
  * when a new req is made, the etag value is checked.
  * if its the same, we know the content hasn't changed
  * making a full request defeats the purpose of an etag, so get around this by making a HEAD request
  * a head request will retrieve only the headers, and if nothing has changed, the processing is done

##IV. Layered System
This means that your client should not be built on the assumption of direct communication with the server. There can be additional layers between the 2 for cacheing a variety of components.
- DO NOT COUNT on a system configuration, ie. ip address, to configure connection to database server. This creates a dependency and relies on the network config rather than the DNS itself. Use DNS.
- By not counting on the client to interact directly with the server, you can insert components and entire sub-systems without interrupting the flow of the application. This allows you to add things such as *logging, access control, and cacheing* to the system

##V. Code on Demand (Optional)
The concept is that when a client requests a resource, it also gets code to act upon it.
- A request doesn't just retrieve a resource, but also the code to ace upon it. 
- We don't have to know or understand the code, just how to run it.
- **Benefit**: the API can grow and extend itself without requiring the client applications upgrade, so you can get new functionality for free
- **Caution** it can be a security risk if from third party code

##VI. Uniform Interfaces
The most complex and powerful of the constraints.
###Four Principles###
1. Identification of Resources - each resource should be uniquely addressable by a particular url
  - generally there is only one url to access a given resource, though not required
  - use pretty url rather than ones with params. **/noun/action/id** *vs* **/?n=noun&a=action&id=id**
2. Need to be able to interact/manipulate with the resources through those representations of the url (name of the resource)
  - only way to interact with the nouns (the location/name of the resource) is with the HTTP verbs (GET POST DELETE PUT)
3. Self Descriptive
  - by making messages standalone with their own processing and cacheing, you can create and use different types of messages simply
  - each message should tell you:
    * if resource is cacheable
    * have any additional code that needs to run
  - you client can be dumb as a result
4. HATEOS - Hypermedia as the engine of application state 
Except for a single fixed entry point, a client does not assume that any particular actions will be available for any particular resources beyond those described in representations previously received.
  - Basically, a choose your own adventure. 
    * start at page 1, then navigate to different pages based on the choices you make (ie. links)
    * at every point in the API, you can do different things with the API, and the different things are represented by links
  - An API can provide an object mapping of name of the resource and the url they are mapped to
    * example, run in bash: `curl https://api.github.com/`

