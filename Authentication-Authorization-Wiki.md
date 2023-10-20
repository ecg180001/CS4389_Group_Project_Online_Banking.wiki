# Overview
This section focuses on the architecture, implementation, and goals related to authentication and authorization in our online banking application. Proper authentication and authorization are crucial for securing users' financial information and transactions.

# Architecture

## Flow
1. Initial Request - The user accesses the app and is directed to the sign-in page.
2. Authentication - Using Next Auth, the user's credentials are verified.
3. Token Generation - Upon successful authentication, a JSON Web Token (JWT) is generated.
4. Authorization - The JWT is used for subsequent authorized requests to various banking features.
5. Session Management - Sessions are managed through Firebase to maintain a secure environment.

## Implementation

### Backend API Routes
* `POST /api/auth/signin` - Authenticate a new user and returns a JWT.
* `POST /api/auth/signout` - Invalidate the current JWT and log out the user.
* `GET /api/auth/session` - Retrieve information about the current session.
* `GET /api/auth/validate` Validate a JWT and return its status.

### 
Frontend Pages and Routes
* `/signin` - Sign-in Page (Unauthorized state)
* `/signup` - Sign-up Page (Unauthorized state)
* `/dashboard` - User Dashboard (Authorized state)
* `/settings` - Account Settings (Authorized state)
* `/` - Home page (Unauthorized state)

## Achieving Security

We want to ensure a secure user experience, as banking is a very sensitive application. Here is how we achieve this in our application.

### Next Auth
* Password Hashing 
* JWT Security (Requests are cryptographically signed with a signature)
* OAuth Provider (Users can login with other applications that implement good security, such as google with MFA)
* Secure Cookies (Values are stored in HTTP only cookies, that reduce the risk of XSS or other attacks)

### Firebase
* Data Encryption
* RBAC Implementation

## Helpful Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Next Auth Documentation](https://next-auth.js.org/)
- [Mantine Documentation](https://mantine.dev/)
- [Firebase Documentation](https://firebase.google.com/docs)