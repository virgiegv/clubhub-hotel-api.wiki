You can visualize the available endpoints at the Swagger page for the project. While running the app, you can access swagger at https://localhost:8080/clubhub/api/v1/swagger/index.html. 

![image](https://github.com/virgiegv/clubhub-hotel-api/assets/9907840/4e1e2f4b-4bc8-4cbb-983b-cf251835d83f)

As can be seen in the screenshot above, I've implemented two separate CRU groups of operations, one for managing the Company resource and one for the Franchise resource. 

The reason for this is that upon Franchise creation, having to create the company that owns it and the person that owns such company is overloading the Franchise resource with more responsibility than it should have. Furthermore, since a company can own multiple Franchises that can be otherwise not related amongst each other, it is more natural to create the company that will own a Franchise first, or obtain it if it already exists. Therefore, the flow to utilize the API is best (and more RESTful) this way: 

1. Create a Company (you can fill company owner information here as well, which is not too problematic given that the Owner-Company relationship is 1:1). 
2. Create a Franchise, and for this you will simply need the associated company's ID which will be visible upon its creation. 
3. At this point, Read and Update operations for both Company and Franchise are available without problem. 

### Creation Operations 
Creating a Company will be straight-forward. You will only need to fill the information of the company and the company owner (including both of their locations) in the JSON that will be sent in the request body. 

Creating a Franchise is an operation that is performed in two steps, although as the user of the API you will only be involved in one of them. You will need to provide in the JSON request body only the url of the franchise, the name it should be stored under, the id of the company that owns the franchise, and the location. The reason for this is that this information is assumed to represent a Franchise's real legal name and location, which is not necessarily related to the website's domain information. 

One of the tools provided to extract information from the url (api.ssllabs.com) tends to take between 1 to 3 minutes to analyze a domain. It would not be appropriate to leave the API's user to wait that long without a response from the server, so the information extracted from this tool will not be available immediately upon creation of the Franchise. Instead, a goroutine is left to run separately to wait for the tool's analysis to be ready, and will update the website data object in the database after it's done. The downside to this is that the user will not receive notification when the information is ready. 

To see if the ssllabs tool information extraction is ready, you can use the GET endpoints at /clubhub/api/v1/franchise/{franchise_id} and /clubhub/api/v1/franchise/ to visualize the Franchise data every minute or so. Once the Protocol and Endpoints field contain values, it means the process has finished.  

The logo url and the whois information, however, WILL be available immediately upon creating the Franchise. 

### Read Operations:
Both Company and Franchise have a GET endpoint that retrieves a resource by its ID. 

Company has a search EP by its name and tax_number fields. This search is donde with exact comparison as of right now. 

Franchise also has a search EP, but this one implements comparison by similarity, meaning that with only a few characters you can already obtain results. The fields for this search were the name of the franchise, the url of the franchise, and the id of the company that owns the franchise. Since the company id is a number, searching by this field will be done with exact comparison. 

### Update Operation: 
Whenever updating a Company or a Franchise, the request body will accept the same JSON used for the Create operations. However, any field included in this JSON will be considered a change in the resource to be performed, so for the sake of efficiency it's recommended to only include the fields that you truly wish to change. 

Franchise Update operations come in two options, a PATCH request and a PUT request. 

The PATCH option refers to the partial update of the Franchise, specifically the Website Domain information associated with the Franchise. This operation is performed by running the same analysis of the url that is done when creating the franchise, so as is the case with the creation operation, some information extracted from the ssllabs API will not be available immediately upon update, but a couple of minutes later. 

The PUT option will be used to update a Franchise's information, but not the website data information. With this option, you can change a Franchise's company, name, location, and even url. If you change the url with this option, data will be inconsistent with the domain information stored. To fix this inconsistency, you can run the PATCH option immediately after. 

### Considerations for the Future

Delete operations have not been considered for development yet. 