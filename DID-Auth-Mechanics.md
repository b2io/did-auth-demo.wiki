1. UI - Loads Sign In Page and Asks for an Auth Request Payload
2. API - Generates Auth Request Payload with unique Challenge
3. UI - Converts Auth Request Payload into a QR Code
4. User/Mobile - Scans, Signs, and Responds back to Server with Auth Response Payload
5. API - Creates an Auth Record
6. UI - Checks for Auth Record (this starts at step 3)
7. API - Returns JWT and Deletes Auth Record
8. UI - Stores JWT and Redirects to Dash