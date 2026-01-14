# First REST API – Spring Boot (Project 2)

##  Project Description
This project is a simple REST API application built using **Spring Boot**.  
The goal of this task is to create a basic RESTful web service, demonstrate the use of Spring Boot annotations, and expose HTTP endpoints that can be tested via browser, Postman, or Swagger UI.

The application uses an in-memory data structure to store and manage data.

---

## 🛠 Technologies Used
- Java 17
- Spring Boot
- Maven
- Spring Web (Spring MVC)
- Springdoc OpenAPI (Swagger UI)
- IntelliJ IDEA

---

##  Project Structure

![root_directory](/pics/root_dir.png)



---

##  How to Run the Application
1. Open the project in **IntelliJ IDEA**
2. Make sure Maven dependencies are downloaded
3. Run the main class:
4. The application starts on:
           
                    http://localhost:8080


---

## 🔗 Available Endpoints
| HTTP Method | Endpoint | Description |
|------------|----------|-------------|
| GET | `/api/products` | Get all products |
| GET | `/api/products/{id}` | Get product by ID |
| POST | `/api/products` | Add a new product |

---

## Testing the API

### Using Swagger UI
Swagger UI is available at:

                http://localhost:8080/swagger-ui/index.html


### Using Postman / Browser
You can also test endpoints using Postman or a web browser.

---

![](/pics/post.png)

### Swagger UI
![](/pics/put_endpoint.png)

### Sample GET Request
![](/pics/get.png)

### Sample POST Request
![](/pics/post.png)

## Exception Handling check 
![](/pics/excepting.png)

### H2 Console Interaction with postman 
![](/pics/H2_console.png)

### Updated some Ids in Postman to check in H2 Console
![](/pics/Updated_H2console_postman.png)
### Check for Updates in H2 Console
![](/pics/Updated_H2Console.png)

---

##  Key Take_Outs 
- The project uses an **in-memory database** (no external database required)
- IDs are generated automatically



