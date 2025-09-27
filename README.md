
# Simple Authentication with Postman

This project demonstrates two authentication methods using Express:
1. Basic Authentication
2. Cookie-based Authentication

## Prerequisites
- Node.js installed on your system
- MongoDB (for cookie authentication)
- Postman to test the API

## Basic Authentication

1. **Start the Server**:
   - Navigate to the `simple_auth` folder.
   - Run `node basic_auth.js` in the terminal to start the server.

2. **Postman Setup**:
   - Open Postman and create a new `GET` request.
   - In the **Authorization** tab, select **Basic Auth**.
   - Enter the following credentials:
     - Username: `admin`
     - Password: `12345`
   - Set the **URL** to `http://localhost:3000/`.
   - Click **Send**.

3. **Expected Response**:
   - A successful authentication will return the desired response.
   - If the authentication fails or no credentials are provided, you will receive a `401 Unauthorized` response.
   ![alt text](image.png)

## Cookie Authentication

1. **Start the Server**:
   - Ensure that MongoDB is running locally or adjust the connection string in `cookie_auth.js`.
   - Run `node cookie_auth.js` to start the server.

2. **Postman Setup**:
   - Open Postman and create a new `POST` request to authenticate.
   - In the **Body** tab, send the necessary data (e.g., username and password).
   - The server will return a `set-cookie` header with the authentication token.

3. **Access Protected Route**:
   - For subsequent requests, create a new `GET` request.
   - In the **Cookies** section of Postman, add the authentication token from the previous request.
   - Send the request to the protected route (e.g., `http://localhost:3000/protected`).
   - If the cookie is valid, the server will return the requested data; otherwise, a `401 Unauthorized` will be returned.
   ![alt text](image-1.png)
   ![alt text](image-2.png)
   ![alt text](image-3.png)

## Dependencies
- Express
- Mongoose (for cookie authentication)
- Cookie-parser
- Crypto
- MongoDB (for cookie storage)

## Running the Project
1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the server:
   ```bash
   node basic_auth.js
   # or
   node cookie_auth.js
   ```

3. Test with Postman using the instructions above.
