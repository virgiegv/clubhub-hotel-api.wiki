# Architecture 

For this project the solution implemented was a single service with a Layered architecture approach.

![Untitled diagram-2024-07-08-080837](https://github.com/virgiegv/clubhub-hotel-api/assets/9907840/2c339cfc-f766-494e-a3cb-89105810423f)

The flowchart above represents the flow of information from the API layer whenever a request is received, to the DB operation to be performed and then all the way back up to produce a response for the request. This is an accurate representation for CRU operations for a Company, and for the Read operations for Franchise. 

The biggest variation occurs with the Create and Update operations for Franchise, which deploy a goroutine to perform http operations to other tools in order to extract information from the franchise's URL. 

![Untitled diagram-2024-07-08-083113](https://github.com/virgiegv/clubhub-hotel-api/assets/9907840/ddda9357-bf2e-46b0-ae66-b1039fa78f4c)

# Design Patters used 

To handle the pool of connections to the Postgresql database used, I implemented the **Singleton Pattern** to ensure only one instance of the database connection was active at all times. When an operation needs to be performed, this instance is called instead of opening more connections. Any open connection to the database created with GORM is actually a connection from the ORM's connection pool that it handles under wraps. 

I also used the **Repository Pattern** (somewhat) to organize the data layer of my code. I abstracted database operations inside this layer so that the service layer only focuses on business logic. 


