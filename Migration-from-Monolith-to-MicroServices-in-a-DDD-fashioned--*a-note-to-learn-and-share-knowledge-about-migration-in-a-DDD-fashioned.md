DDD = Domain Driven Design

### Things to consider:

#### 1. Team member
Team member's count is important when do a microservices. 
>"n number of services must be maintained by n number of teams".

It's obvious that when it comes to have multiple services we must have dedicated teams that focus on iterating the apps, which means faster iteration than before. Because the purpose for doing microservices is that you can deliver faster and increase the ease of maintaining the apps compared to when it is a single monolith app.

#### 2. Patterns on existing monolith app
Communication between services can be establish using an Interface provided by the corresponding service that has the _wanted_ resources. Every query shouldn't be called directly from the controller, but must through the Interface (in rails for business logic we can use Service, and for presentation we can use Presenter & Facade).
> Controller -> Interface(Service/Presenter/Facade) -> Model(ActiveRecord)

On behalf this, so we have to make sure our design is following the DDD style first before doing a REAL migration to microservices or we'll run out of resources and team member soon. This could help the time that we spent on migration process in the future, since experience from big company, migration always took at least 6 months to 3 year and a lot of resources (Gojek case, BBM case, etc. etc.) with zero downtime.