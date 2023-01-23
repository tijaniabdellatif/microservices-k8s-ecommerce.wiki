# Context : 

In this step of the application, we will try to solve the problem of authentication using one service for now 

# Authentication strategie 
![04-03 - auth](https://user-images.githubusercontent.com/11317119/214053710-bee18d8f-3779-4f3f-bf8d-387e0a15607b.png)

## Explanation : 

Seeing the code in branch `dev`, we already setup the model and the propreties inside, for now we must make sure that the authentication is following the best practices 

- For now always send back a identifier like a cookie or a JWT to confirm the persistance of the user 
- Must of the service we will be refactored once adding new services

## Options :
### Option 1 : Individual Service rely on auth service  

When trying to create other services, like buying service, we must know if the user is authenticated and we must synchronize request between services to let them know that the user is authenticated (using JWT or a cookie concept), this option rely on the concept of base auth service that provides logic to the other services using synchronized communication.
![04-14 - two drawio](https://user-images.githubusercontent.com/11317119/214057039-0cba013b-cd3c-4b6c-8825-b48d01b8620f.png)

### Option 2 : Individual Service rely on auth service as a gateway

The concept is the request is using auth service as a gateway to verify if the user is authenticated, the request is waiting to be relied on the service requesting it once the gateway verify the logic 

![04-15 - 1 5 drawio](https://user-images.githubusercontent.com/11317119/214059190-17d2e0d7-b638-463b-8a56-b969fc28b639.png)

### Option 3 : Individual service is responsible of authentication logic 

This option is taking the designs above and reduce a one step check in the pattern, the individual service is making his own business logic and know how to authenticate the user or to verify if the user is authenticated
![04-13 - one drawio](https://user-images.githubusercontent.com/11317119/214060053-2a90b98a-5ab8-46e1-b0bc-99f16c39b40e.png)

## JWT vs Cookies : Quick reminder 
### Cookies 🍪 
Imagine we have a client side sending a request to a server the client side receive a `Response` with headers attached containing the cookie content, the information sent is automatically stored in the client side so whenever a Request is sent to the server the client side will make sur to take the information of the cookie and send it back to the server as a cookie header

### JWT 🔐 
With a json web token everything is an algorithm to take a payload data like `{id:'12e',data:value}` and transform it to an encoded data, once we have the token, The client side send a request into different nature :  
- Authorization headers Or
- Body content Or
- Cookie content in headers

In this approach we have more security by applying some verification logic like expiration time or whenever a logic is called we verify if the user token is expired and exist.

### Reviewing differences : 

![05-04 - jwtcookie drawio](https://user-images.githubusercontent.com/11317119/214078099-fafbbdb0-6a78-492a-90c8-de91fd2c2215.png)



# Main idea : 

In order to solve the problem of microservices authentication we will choose a design pattern and a way to make the services aware of the authentication pattern regardless of the service itself and the programming language choosen

![05-09 - summary drawio](https://user-images.githubusercontent.com/11317119/214081101-25bdc855-e34d-4329-b038-45f46e598c51.png)
