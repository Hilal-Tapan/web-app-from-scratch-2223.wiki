### Routing within SPA
A single page application (SPA) is a web application that loads just one HTML page and dynamically changes that page's content in response to user input. Every time a user clicks a link or takes an action, the SPA updates the information on the current page as opposed to loading new pages.

Because it enables users to switch between various views or components within the application, routing is a crucial component of creating an SPA. By using routing, you can specify distinct URLs for various views, allowing users to access those views straight from the address bar of their browsers or by clicking links within the application.

It would be difficult to design a smooth user experience for your customers without routing.


***


### Hash based routing
Hash based routing is the routing I went with. There was a lot of information available about it online which made it very accessible for me to work with it. 

Hash-based routing is a technique used to efficiently route requests to a particular resource or endpoint in a distributed system. In this method, a hash function is used to map the request to a specific server or node in the network.

Here's how it works:

1. A hash function is applied to the request URL or request header to generate a hash value.
2. The hash value is then used to identify a specific server or node in the network.
3. The request is forwarded to the identified server or node.
4. This technique is commonly used in load balancing and content distribution networks (CDNs) to distribute traffic across multiple servers or nodes. Hash-based routing helps to evenly distribute traffic and prevent overloading of any one server or node, which can improve system performance and availability.

Hash-based routing is also known as consistent hashing, as the hash function provides a consistent mapping of requests to specific nodes, even as the number of nodes in the network changes. This allows for easy scaling of the system as additional nodes can be added without disrupting the existing routing scheme.





