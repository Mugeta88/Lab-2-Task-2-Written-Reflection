# Lab-2-Task-2-Written-Reflection

1. ## The Over-fetching Problem:
When a client makes an API request to a server for data it does so to endpoints that are fixed and thus send back fixed data sets. Designing API requests that send back the exact data needs of the clients is quite complex. In REST APIs there’s something called overfetching where your API request sends more data than you need. While underfetching is the receiving of less data than you would want. Using GraphQL you’d simply need to dictate exactly what data you want in the query and thus you end up with a response only including the dataset that you requested from that endpoint.

2. ## Endpoint and Schema Philosophy:
With a REST API you have multiple endpoints for the different resources. The issue with this is that it will lead to overfetching where you get back all the data from that resource, even if you only needed a small, more specific piece of data. While GraphQL a schema is used that offers specificity where the client gets back the exact data they need from a single endpoint. This schema uses query language that is used to only send your requested data. It’s great for frontend developers because they know that if there’s any API design changes in the backend they will get instant feedback from the frontend when querying it. Also, it is more flexible and more efficient for making complex queries.

3. ## Caching and Complexity:
Caching in REST API can better leverage the web for caching requests which will reduce the load on the backend and improve performance. This is done by using HTTP’s caching mechanism. A use case for using GraphQL is if you’re building a data heavy app with interrelated data that’s more complex, it is more flexible, and better for real time applications.
