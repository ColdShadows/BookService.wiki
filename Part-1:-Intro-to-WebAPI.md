Questions to answer:

Q1. What's different in the routing between this application and the previous application?

A. The application seems to have the same {controller}/{action}/{id} format in the RouteConfig.cs routing, although the initial views are a bit different in name and format. The WebApiConfig added in a WebAPI project however, appears to map the http attribute routes, and http routes. The route appears in the form of api/{controller}/{id}.
