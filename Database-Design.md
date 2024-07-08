# Entity Relationship Diagram

![image](https://github.com/virgiegv/clubhub-hotel-api/assets/9907840/3d980b6b-a868-411c-9898-ed48f723be9c)

## The diagram above shows the way the entities of the system are stored in the PostgreSQL database and how they interact. 

This section will explain some of the decisions taken when modelling the data for Franchises according to the project's requirements. 

## 1. Regarding Location and Cities 

Rather than giving the Location entity a field for city and a field for country, I thought it would be more meaningful to separate them into an entity that represents a real city located somewhere in the world. This way, if we have multiple companies or franchises based in Paris, France, we don't have to store those values so many times in our database, we can have them associated to the same City instead. Should we in the future decide to expand functionality based on geographic location (i.e, implementing different rates for hotel bookings depending on when a city or country enters peak season) it would be easier to isolate franchises or companies that are in the same area. 

## 2. Regarding Owner and their contact information 

The data model shared alongside the requirements showed the contact information as yet another entity associated to a company's owner. I decided to merge it into the Owner entity instead. The reason for this is that an Owner in this model represents a real life person that is going to answer for a company, whether it's a founder, a CEO, etc. Since we can assume that a person and their contact information will be a 1:1 relationship, it's easier to understand to have such information as fields of an Owner instance. 

## 3. Regarding a Franchise's domain information 

The information requested to be extracted from a franchise's website url from multiple sources upon creation was decided to be stored in a single entity that represents such website. However, the data for the different endpoints that are reached with the analysis tool recommended were decided to be stored in their own table, so as to retain the 1:N nature of the relationship. 

The way this information is retrieved is explained in detail in its own section. 