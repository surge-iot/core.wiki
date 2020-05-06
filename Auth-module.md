Auth module handles authentication and authorization. 

Dependencies: [Users module](users-module)

Routes:
- register: Creates a new user
- login: Verifies a user and responds with a JWT

Provides:
- JwtAuthGuard: Protects routes with JWT
- LocalAuthGuard: Validates a user based on `email` and `password`.