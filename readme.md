# Niteo Player – Backend Architecture & Technical Documentation

**Repository:** https://github.com/sr237/Niteo_player

Niteo Player is a backend application built using Node.js, Express.js and MongoDB. It focuses on implementing core backend functionalities required by a media-oriented application, including user registration, authentication, session management, profile management and cloud-based media uploads.

The project follows a modular backend architecture in which routing, middleware, controllers, database models and utility functions have separate responsibilities.

The primary objective is to understand how a backend processes HTTP requests, validates user credentials, manages authentication tokens, communicates with a database and handles external media storage.

---

# 1. Technology Stack

## 1.1 Node.js – JavaScript Runtime Environment

Node.js is an open-source JavaScript runtime built on Chrome's V8 JavaScript engine. It enables JavaScript execution outside the browser, making it possible to build server-side applications.

Node.js uses an event-driven, non-blocking I/O model. This is particularly useful for backend applications that frequently perform I/O operations such as database queries, file uploads and API requests.

### Why Node.js is used in Niteo Player

The backend needs to handle multiple types of operations:

- Receiving requests from frontend clients.
- Executing authentication and authorization logic.
- Performing database operations through MongoDB.
- Uploading media to Cloudinary.
- Managing files temporarily on the server.

Node.js provides the runtime environment in which all these operations execute.

### Important internal concepts

**Event Loop:** Node.js uses an event loop to coordinate asynchronous operations. Instead of blocking the main JavaScript execution thread while waiting for I/O, it can process other available tasks.

**Non-blocking I/O:** Operations such as database communication and file handling can execute asynchronously, allowing the application to remain responsive.

**Modules:** Node.js supports modular development through imports and exports, allowing different application responsibilities to be separated into files.

---

## 1.2 Express.js – Backend Web Framework

Express.js is a lightweight web framework built on Node.js. It provides abstractions for handling HTTP requests, defining API routes, managing middleware and sending responses.

While Node.js provides the runtime and lower-level networking capabilities, Express simplifies the development of REST APIs.

### Why Express is used

Niteo Player requires several endpoints for different user operations. Express provides a structured way to define these endpoints and connect them to the appropriate business logic.

Its main responsibilities include:

- Creating and configuring the backend application.
- Defining API routes.
- Processing incoming HTTP requests.
- Registering middleware.
- Handling request-response cycles.
- Managing errors and responses.

### Important Express concepts

**Routing:** Maps an HTTP method and URL to a particular controller function.

**Middleware:** Functions executed during the request-response lifecycle. They can inspect requests, validate information, modify request objects or terminate requests.

**Request object:** Contains information sent by the client, including body data, URL parameters, query parameters, headers and cookies.

**Response object:** Used by the backend to return HTTP status codes, JSON data, cookies and other response information.

**Router:** Allows endpoints to be grouped into separate modules instead of defining every route inside the main application file.

---

## 1.3 MongoDB – NoSQL Database

MongoDB is a document-oriented NoSQL database that stores data in BSON (Binary JSON) documents.

Unlike relational databases, which organise information into tables with predefined relationships, MongoDB uses collections containing documents.

### Why MongoDB is used

The application needs persistent storage for user-related information, including:

- Usernames and email addresses.
- Password hashes.
- Profile and cover-image URLs.
- Authentication refresh tokens.
- User-related media references.

MongoDB provides a flexible document structure that works naturally with JavaScript objects.

### Important concepts

**Database:** The logical container holding application data.

**Collection:** A group of related documents, similar conceptually to a table in relational databases.

**Document:** An individual record containing fields and values.

**ObjectId:** A unique identifier commonly used to identify MongoDB documents.

**CRUD operations:** Create, Read, Update and Delete operations used to manage persistent data.

**Indexing:** Improves query performance by maintaining data structures that help MongoDB locate documents efficiently.

---

## 1.4 Mongoose – Object Data Modeling (ODM)

Mongoose is an ODM library that provides a structured interface between Node.js applications and MongoDB.

MongoDB itself is schema-flexible, but application development often requires predictable data structures and validation rules. Mongoose provides these abstractions.

### Why Mongoose is used

In Niteo Player, Mongoose is responsible for modelling user information and performing database operations.

Its major responsibilities include:

**Schema Definition:** Defines the expected fields, data types, validation rules and constraints of a document.

**Model Creation:** Converts a schema into a model that provides methods for interacting with a MongoDB collection.

**Validation:** Checks whether documents satisfy the defined rules before saving.

**Middleware Hooks:** Allows functions to execute at specific stages of document operations, such as before saving.

**Custom Instance Methods:** Allows application-specific functionality to be associated with individual model documents.

### Important distinction

MongoDB and Mongoose are not the same thing.

- MongoDB is the actual database engine responsible for storing data.
- Mongoose is the application-level library responsible for modelling and interacting with that data.

### How Mongoose is used in this project

The User model defines the structure of user documents.

It also contains custom methods for:

- Checking password correctness.
- Generating access tokens.
- Generating refresh tokens.

A pre-save hook is used for password hashing. This ensures that password hashing is performed automatically before the user document is persisted, provided the password has been modified.

This separates data-related behaviour from the controller logic.

---

# 2. Authentication and Security

## 2.1 JWT – JSON Web Token

JWT is a compact, URL-safe token format used to securely transmit claims between parties.

In backend applications, JWT is commonly used for stateless authentication. Once a user successfully logs in, the server generates a signed token that can be presented with subsequent requests.

### Why JWT is used in Niteo Player

Instead of asking users to provide their credentials with every request, the application issues authentication tokens after successful login.

These tokens allow the backend to identify users accessing protected endpoints.

### Structure of a JWT

A JWT consists of three parts:

**1. Header**

Contains metadata about the token, including its type and signing algorithm.

**2. Payload**

Contains claims such as the user ID, email or username, depending on the token-generation logic.

**3. Signature**

Generated using the encoded header, payload and a secret or private key. It allows the receiving server to verify that the token has not been modified.

An important security distinction is that a standard signed JWT is not encrypted. Its payload can be decoded, so sensitive information such as passwords should never be included.

### Access Token

The access token is the credential used to access protected APIs.

Characteristics:

- Has a relatively short expiration duration.
- Contains user-identification claims.
- Is verified by authentication middleware.
- Uses a dedicated signing secret.

### Refresh Token

The refresh token is used to obtain a new access token after the existing access token expires.

Characteristics:

- Has a longer expiration duration.
- Uses a separate signing secret.
- Is stored against the user record in MongoDB.
- Is validated before issuing replacement tokens.

### Why use two tokens instead of one?

Using separate access and refresh tokens improves session management.

The access token can have a short lifetime, limiting the period during which a compromised token remains usable.

The refresh token allows the user to maintain their session without repeatedly entering their password.

---

## 2.2 bcrypt – Password Hashing

bcrypt is a password-hashing algorithm designed to make password verification computationally expensive.

Passwords should never be stored in plain text because database exposure would directly reveal users' credentials.

### Why bcrypt is used

Niteo Player uses bcrypt to protect user passwords before storing them in MongoDB.

It performs two important operations:

**Password Hashing:** Converts a plain-text password into a one-way password hash using a salt and configurable computational cost.

**Password Verification:** Compares a password entered during login against the previously stored hash.

### Salt and Cost Factor

A salt is a random value incorporated into the hashing process. It ensures that identical passwords do not necessarily produce identical hashes.

The cost factor determines the computational effort required to generate the hash. A higher cost makes password-guessing attacks more expensive, although it also increases authentication processing time.

### Integration with Mongoose

The project uses a Mongoose pre-save hook to hash the password before persisting the user document.

A custom model method performs password verification during login.

This approach centralises password-related functionality inside the User model rather than repeating it across controllers.

---

# 3. Media Upload and Storage

## 3.1 Multer – Multipart Form Data Processing

Multer is Express middleware designed to handle multipart/form-data requests, particularly those containing uploaded files.

Ordinary JSON request bodies are not suitable for transmitting files in the same way as multipart form submissions.

### Why Multer is used

Registration and profile-management operations can include image uploads.

Multer processes the incoming multipart request and makes uploaded file information available to the application.

### Internal working

1. The client sends a multipart/form-data request.
2. Multer intercepts the request as middleware.
3. It identifies the uploaded file fields.
4. It writes files to the configured temporary directory.
5. File metadata and paths become accessible to the controller.

### Disk Storage

The project uses Multer's disk storage mechanism.

This means files are temporarily stored on the server's filesystem instead of being held entirely in memory.

The configured temporary location is used before the files are uploaded to Cloudinary.

### Multiple File Uploads

The registration operation supports different file fields, such as:

- Avatar.
- Cover image.

Multer's field-based upload configuration allows the application to distinguish between these files and impose per-field file-count limits.

---

## 3.2 Cloudinary – Cloud Media Management

Cloudinary is an external cloud platform for uploading, storing, transforming and delivering media files.

It removes the need to depend entirely on local server storage for user-uploaded images.

### Why Cloudinary is used

Storing images directly on an application server introduces problems related to storage capacity, deployment environments, backup management and media delivery.

Cloudinary provides dedicated infrastructure for media storage and delivery.

### Upload workflow

The application uses a utility function responsible for uploading local files to Cloudinary.

Its responsibilities include:

1. Receiving a local file path.
2. Checking whether the temporary file exists.
3. Uploading the file to Cloudinary.
4. Receiving the upload response.
5. Returning the media URL and associated metadata.
6. Removing the local temporary file after successful upload.

### Why store URLs in MongoDB?

The application does not need to store the entire image binary inside the user document.

Instead, it stores the URL returned by Cloudinary.

This separates two responsibilities:

- MongoDB manages user-related application data.
- Cloudinary manages media storage and delivery.

This is a common architectural pattern in modern web applications.

---

# 4. Other Middleware and Utilities

## 4.1 CORS – Cross-Origin Resource Sharing

CORS is a browser-enforced security mechanism that controls whether a web application from one origin can access resources from another origin.

An origin consists of a protocol, domain and port.

For example, a frontend running on one local development port and a backend running on another port have different origins.

### Why CORS is needed

The frontend and backend may be deployed separately.

The backend needs to explicitly permit the frontend origin to access its APIs.

In Niteo Player, CORS configuration is used to specify the permitted origin and allow credentialed requests.

### Credentials

The credentials option is particularly relevant when authentication relies on cookies.

For cookie-based cross-origin requests, both the backend and frontend must be configured appropriately.

CORS is not an authentication mechanism. It controls browser access and does not prevent direct API requests from other clients.

---

## 4.2 Cookie Parser

Cookie Parser is Express middleware that extracts cookies from incoming HTTP requests.

When a browser sends cookies with an API request, Cookie Parser makes their values accessible through the Express request object.

### Why it is needed

Niteo Player uses cookies to transport authentication tokens.

The authentication middleware needs to extract the access token from the incoming request before verifying it.

Cookie Parser provides the mechanism for reading these cookies.

### HttpOnly Cookies

The project uses cookie options such as HttpOnly and Secure.

- HttpOnly prevents browser-side JavaScript from reading the cookie.
- Secure restricts cookie transmission to HTTPS connections.

These settings help reduce exposure of authentication credentials.

---

## 4.3 dotenv – Environment Configuration

dotenv loads configuration values from an environment file into the Node.js process environment.

### Why it is needed

Backend applications depend on configuration values that should not be hardcoded into source files.

Examples include:

- MongoDB connection string.
- JWT signing secrets.
- Token expiration settings.
- Cloudinary credentials.
- Server port.
- Permitted frontend origin.

Environment-based configuration separates application logic from deployment-specific settings.

Sensitive environment files should never be committed to a public repository.

---

# 5. Project Architecture and Folder Responsibilities

The project follows a modular backend structure.

## Entry Point – index.js

This is the application's startup file.

Responsibilities:

- Loads environment configuration.
- Initiates the MongoDB connection.
- Starts the HTTP server after successful database connectivity.
- Handles startup failures.

The application should not start accepting database-dependent requests before the database connection is established.

## Application Configuration – app.js

Responsible for creating and configuring the Express application.

It registers:

- CORS.
- JSON parsing middleware.
- URL-encoded parsing middleware.
- Cookie Parser.
- Static file serving.
- API routers.

This separation ensures that application configuration remains independent of server startup.

## Database – db/index.js

Contains the database connection logic.

It uses Mongoose to establish a connection with the MongoDB instance using the configured connection URI.

Connection failures are handled during application startup.

## Models – models/user.models.js

Contains the User schema and model.

Responsibilities:

- Defines the user document structure.
- Applies field-level validation.
- Defines password hashing hooks.
- Provides password comparison functionality.
- Provides JWT generation methods.

## Controllers – controllers/user.controller.js

Contains the application's user-related business logic.

A controller receives the request, performs the necessary operations and returns the response.

Main controller responsibilities include:

| Controller | Functionality |
|---|---|
| registerUser | Creates a new user account |
| loginUser | Authenticates credentials and issues tokens |
| logoutUser | Invalidates the stored refresh token and clears cookies |
| refreshAccessToken | Validates a refresh token and issues replacement tokens |
| changeCurrentPassword | Verifies the old password and updates the password |
| getCurrentUser | Retrieves the authenticated user's information |
| updateAccountDetails | Updates user account information |
| updateUserAvatar | Uploads and updates the avatar |
| updateUserCoverImage | Uploads and updates the cover image |

## Routes – routes/user.routes.js

Defines the public and protected API endpoints.

It connects HTTP methods and URL paths with middleware and controller functions.

For example, registration requires file-processing middleware before the registration controller.

Logout requires JWT verification before the logout controller.

## Middleware – middlewares/

Contains reusable request-processing functions.

**auth.middleware.js**

Responsible for authentication.

It extracts the access token, verifies its signature and expiry, retrieves the corresponding user from MongoDB, attaches the user to the request and allows the request to proceed.

**multer.middleware.js**

Responsible for configuring multipart file processing and temporary disk storage.

## Utilities – utils/

Contains reusable functionality that does not belong exclusively to one controller.

**asyncHandler.js**

Wraps asynchronous controller functions and forwards rejected promises to Express error handling.

This avoids repeating asynchronous error-handling logic in every controller.

**ApiErrorHandle.js**

Provides a custom error representation with information such as HTTP status codes and error messages.

It helps maintain consistent error responses.

**ApiResponse.js**

Provides a standard response structure containing the status code, returned data and message.

**cloudinary.js**

Contains the reusable Cloudinary upload utility, including local-file handling and cleanup.

---

# 6. Complete Application Workflow

Understanding the request lifecycle is more important than memorising individual technologies.

## 6.1 Application Startup

The backend startup process follows this sequence:

1. Node.js executes the entry-point file.
2. dotenv loads the environment configuration.
3. The application initiates the MongoDB connection through Mongoose.
4. After a successful connection, the Express application starts listening on the configured port.
5. The server is now ready to accept incoming API requests.

This ensures that database-dependent endpoints do not execute before database connectivity is established.

## 6.2 User Registration – Complete Request Lifecycle

Registration involves both database operations and external media storage.

### Phase 1: Request Reception

The frontend submits user information through a multipart/form-data request.

This includes text fields such as username, email and password, along with optional media files.

### Phase 2: File Processing

The registration route invokes Multer before the controller.

Multer processes the multipart request and temporarily stores the uploaded files on the server.

### Phase 3: Input Validation

The registration controller extracts the submitted information and checks whether required fields are available.

It also checks whether the username or email already exists in the database.

This prevents duplicate account creation.

### Phase 4: Cloud Upload

The controller passes the temporary image paths to the Cloudinary utility.

Cloudinary uploads the files and returns their corresponding URLs.

The local temporary files are cleaned up after successful uploads.

### Phase 5: Database Persistence

The controller creates the new user document through the Mongoose User model.

During the save lifecycle, the Mongoose pre-save hook checks whether the password has been modified.

If it has, bcrypt hashes the password before it is stored.

The user document is then persisted in MongoDB.

### Phase 6: Response

The controller returns the newly created user information through a standard API response.

Sensitive information such as the password hash and refresh token should be excluded.

## 6.3 Login – Complete Authentication Lifecycle

Login establishes an authenticated session for an existing user.

### Phase 1: Credential Submission

The client sends the user's email or username and password.

### Phase 2: User Lookup

The controller searches MongoDB for the corresponding user using Mongoose.

If the user does not exist, authentication fails.

### Phase 3: Password Verification

The entered password is checked against the stored bcrypt hash using the User model's password comparison method.

The original password is never retrieved from the database.

### Phase 4: Token Generation

After successful password verification, the application generates:

- Access token.
- Refresh token.

Each token is signed with its respective secret and expiration configuration.

### Phase 5: Refresh Token Persistence

The generated refresh token is stored in the user's MongoDB document.

This enables the application to validate refresh-token requests against the currently stored token.

### Phase 6: Cookie Generation

The tokens are sent through cookies with the configured security options.

The client can then use these cookies for subsequent authenticated requests.

## 6.4 Protected Route – Authentication Lifecycle

Certain endpoints should only be accessible to authenticated users.

The authentication middleware is executed before the protected controller.

The sequence is:

1. The client sends a request containing an access token.
2. Cookie Parser makes incoming cookie values accessible.
3. The authentication middleware extracts the access token from the cookie or Authorization header.
4. JWT verification checks the signature and expiration.
5. The decoded token provides the user's identifier.
6. Mongoose retrieves the corresponding user document.
7. Sensitive fields such as the password and refresh token are excluded from the retrieved user object.
8. The authenticated user is attached to the request.
9. The middleware calls next(), allowing the controller to execute.

The controller can now operate using the authenticated user's identity instead of trusting a user ID supplied directly by the client.

## 6.5 Logout – Session Invalidation

Logout terminates the application's stored refresh-token session.

The logout controller:

1. Identifies the authenticated user through the request object.
2. Updates the user's MongoDB document.
3. Sets the stored refresh token to null.
4. Clears the access-token and refresh-token cookies.
5. Returns a successful logout response.

One technical distinction: clearing the browser cookies and invalidating the refresh token are separate operations. Clearing cookies removes the client's stored credentials, while invalidating the refresh token prevents its reuse through the application's refresh mechanism.

A previously issued access JWT may remain cryptographically valid until its expiration unless additional server-side revocation checks are implemented.

## 6.6 Refresh Token – Maintaining User Sessions

Access tokens have limited validity.

When the access token expires, the client can request a replacement using the refresh token.

The refresh operation follows this sequence:

1. The client submits its refresh token.
2. The server verifies the refresh token using the refresh-token secret.
3. The decoded user ID is used to retrieve the user document.
4. The supplied refresh token is compared with the token stored in MongoDB.
5. If validation succeeds, a new access token is generated.
6. A replacement refresh token is also generated.
7. The database is updated with the replacement refresh token.
8. New authentication cookies are issued.

This process is commonly called refresh-token rotation.

It allows the application to maintain user sessions without requiring repeated password authentication.

---

# 7. Important Backend Concepts Used in the Project

## REST API

REST (Representational State Transfer) is an architectural style used for designing network-based applications.

The application exposes endpoints that represent resources and use HTTP methods to perform operations.

Common methods:

- GET: Retrieve resources.
- POST: Create resources or initiate operations.
- PATCH: Partially update resources.
- PUT: Replace resources.
- DELETE: Remove resources.

The application uses versioned API paths to organise its endpoints.

## HTTP Status Codes

Status codes communicate the outcome of an HTTP request.

Important examples:

- 200 – Successful request.
- 201 – Resource successfully created.
- 400 – Invalid request.
- 401 – Authentication required or invalid credentials.
- 403 – Access forbidden.
- 404 – Resource not found.
- 500 – Internal server error.

## Async/Await and Promises

Node.js backend operations frequently involve asynchronous work.

Database queries, password hashing and cloud uploads return promises.

Async/await provides a readable way to coordinate these operations without blocking the JavaScript execution thread while waiting for I/O.

Promises represent the eventual success or failure of asynchronous operations.

## Higher-Order Functions

A higher-order function accepts another function as an argument or returns a function.

The project's asynchronous handler is an example.

It receives a controller function and returns a wrapper that handles rejected promises by forwarding errors to Express.

## Middleware Chain

Express middleware forms a request-processing pipeline.

Each middleware can:

- Execute logic.
- Modify request or response objects.
- Terminate the request.
- Pass control to the next middleware.

The order of middleware registration matters because request processing follows that order.

## Authentication vs Authorization

Authentication answers: Who is making the request?

Authorization answers: Is that user allowed to perform this operation?

JWT verification primarily establishes authentication. Additional ownership and role checks are needed for authorization.

---

# 8. API Endpoint Reference

The user-related operations intended by the controllers include:

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/v1/users/register | Register a new user |
| POST | /api/v1/users/login | Authenticate a user |
| POST | /api/v1/users/logout | End the authenticated session |
| POST | /api/v1/users/refresh-token | Refresh authentication tokens |
| PATCH | /api/v1/users/change-password | Change password |
| GET | /api/v1/users/current-user | Retrieve authenticated user |
| PATCH | /api/v1/users/update-account | Update account information |
| PATCH | /api/v1/users/update-avatar | Update profile image |
| PATCH | /api/v1/users/update-coverImage | Update cover image |

The endpoint reference describes the intended controller functionality. A controller is not externally accessible until its corresponding route has been registered.

---

# 9. Security Considerations

Several security principles are relevant to this architecture:

1. Passwords should only be stored as secure hashes, never as plain text.
2. JWT signing secrets must remain outside source control.
3. Access and refresh tokens should have separate signing secrets.
4. Refresh-token rotation should be implemented with proper validation and revocation.
5. Cookies should use appropriate HttpOnly, Secure and SameSite settings.
6. CORS should allow only trusted frontend origins.
7. File uploads should enforce file-size, MIME-type and content validation.
8. Temporary files should be cleaned up even when external uploads fail.
9. Sensitive fields should be excluded from API responses.
10. Authentication should be complemented by authorization checks wherever resource ownership matters.

---

# 10. Potential Improvements

The current implementation provides a foundation for backend development. The following areas would make it more robust:

- Complete registration of all implemented controller routes.
- Centralised error-handling middleware.
- Input validation using Zod or Joi.
- Rate limiting for authentication endpoints.
- Improved file-upload validation.
- Consistent temporary-file cleanup.
- Stronger refresh-token rotation and revocation handling.
- Automated API and integration testing.
- Structured logging instead of console-only debugging.
- Additional video and media-related models and endpoints.

---

# 11. Interview Preparation – Questions Based on Niteo Player

### Backend Architecture

**Q1. Explain the overall architecture of your project.**

Niteo Player follows a modular Express backend architecture. Routes map incoming requests to controllers, middleware handles request processing and authentication, controllers execute business logic, Mongoose models interact with MongoDB, and utility modules provide reusable functionality such as error handling and Cloudinary uploads.

**Q2. Why did you separate routes, controllers and models?**

Separation of concerns improves maintainability. Routes handle endpoint mapping, controllers handle business logic and models manage data structures and database interactions. Changes in one layer can be made without unnecessarily affecting the others.

### Database

**Q3. What is the difference between MongoDB and Mongoose?**

MongoDB is the document-oriented database, while Mongoose is the ODM library that provides schemas, validation, middleware and model-based database interactions.

**Q4. What is a Mongoose pre-save hook?**

It is middleware that executes before a document is saved. In this project, it is used to hash the password whenever the password field is modified.

### Authentication

**Q5. Why do you use access and refresh tokens?**

Access tokens authenticate normal API requests and have a shorter validity period. Refresh tokens allow the client to obtain new access tokens without repeatedly submitting credentials.

**Q6. What happens inside JWT verification middleware?**

The middleware extracts the token, verifies its signature and expiration, identifies the user from its claims, retrieves the corresponding user document and attaches it to the request before passing execution to the controller.

**Q7. Why use bcrypt instead of normal hashing?**

bcrypt is specifically designed for password storage. It incorporates salts and a configurable computational cost, making brute-force attacks more expensive.

### File Uploads

**Q8. Explain the difference between Multer and Cloudinary.**

Multer handles incoming multipart/form-data requests and temporarily stores uploaded files on the server. Cloudinary provides permanent cloud-based media storage and delivery.

**Q9. Why store image URLs instead of image binaries in MongoDB?**

It separates media storage from application data. MongoDB stores user information and references to media, while Cloudinary handles media storage and delivery.

### Middleware

**Q10. What is the difference between middleware and controllers?**

Middleware performs intermediate request-processing operations, such as authentication and file parsing. Controllers execute the endpoint's main business logic and produce the response.

**Q11. Why is Cookie Parser required?**

It extracts cookies from incoming requests, allowing authentication middleware to access JWTs transported through cookies.

**Q12. Does CORS prevent unauthorised API access?**

No. CORS controls cross-origin requests made by browsers. Actual authentication and authorization must be enforced on the backend.

---

# 12. Final Project Understanding

Niteo Player demonstrates the backend fundamentals required to build a modular web application.

The architecture combines:

- Node.js for server-side JavaScript execution.
- Express.js for API development and request handling.
- MongoDB for persistent document storage.
- Mongoose for schema modelling and database operations.
- JWT for token-based authentication.
- bcrypt for password hashing and verification.
- Multer for multipart file processing.
- Cloudinary for cloud media management.
- CORS and Cookie Parser for cross-origin and cookie handling.

The most important part of understanding this project is the interaction between these components.

For example, registration is not simply a database insertion. It involves request parsing, validation, file processing, external cloud uploads, password hashing and database persistence.

Similarly, login is not simply checking an email and password. It involves credential verification, token generation, refresh-token persistence and secure cookie handling.

**The core learning outcome is understanding how independent backend components work together to implement a complete request-response and authentication lifecycle.**

**Author:** Shubhankar Rawat  
**GitHub:** https://github.com/sr237
