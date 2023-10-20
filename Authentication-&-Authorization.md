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


### OAuth2 and Third-Party Providers
In addition to basic email/password authentication, we plan to implement OAuth2 for social login functionality. This will initially include Google as a provider but can be extended to others like Facebook, Twitter, etc. This is achieved through a separate routing shown in the sequence diagram below (modified from next-auth).

```mermaid
sequenceDiagram
    participant Browser
    participant App Server
    participant Auth Server (Google)
    Note left of Browser: User clicks on "Sign in"
    Browser->>App Server: GET<br/>"api/auth/signin"
    App Server->>App Server: Computes the available<br/>sign in providers<br/>from the "providers" option
    App Server->>Browser: Redirects to Sign in page
    Note left of Browser: Sign in options<br/>are shown the user<br/>(Google, Twitter, etc...)
    Note left of Browser: User clicks on<br/>"Sign in with Google"
    Browser->>App Server: POST<br/>"api/auth/signin/google"
    App Server->>App Server: Computes sign in<br/>options for Google<br/>(scopes, callback URL, etc...)
    App Server->>Auth Server (Google): GET<br/>"accounts.google.com/o/oauth2/auth"
    Note left of Auth Server (Google): Sign in options<br> are supplied as<br/>query params<br/>(clientId, <br/>scope, etc...)
    Auth Server (Google)->>Browser: Shows sign in page<br/>in accounts.google.com<br/>to the user
    Note left of Browser: User inserts their<br/>credentials in Google
    Browser->>Auth Server (Google): Google validates the inserted credentials
    Auth Server (Google)->>Auth Server (Google): Generates one time access code<br/>and calls callback<br>URL defined in<br/>App settings
    Auth Server (Google)->>App Server: GET<br/>"api/auth/google/callback?code=123"
    App Server->>App Server: Grabs code<br/>to exchange it for<br/>access token
    App Server->>Auth Server (Google): POST<br/>"accounts.google.com/o/oauth2/token"<br/>{code: 123}
    Auth Server (Google)->>Auth Server (Google): Verifies code is<br/>valid and generates<br/>access token
    Auth Server (Google)->>App Server: { access_token: 16C7x... }
    App Server->>App Server: Generates JWT and<br/>stores session in firebase
    App Server->>Browser: You're now logged in!
```


## Achieving Security

We want to ensure a secure user experience, as banking is a very sensitive application. Here is how we achieve this in our application through authentication and authorization.

### Next Auth
* Password Hashing 
* JWT Security (Requests are cryptographically signed with a signature)
* OAuth Provider (Users can login with other applications that implement good security, such as google with MFA)
* Secure Cookies (Values are stored in HTTP only cookies, that reduce the risk of XSS or other attacks)

### Firebase
* Data Encryption
* RBAC Implementation (Fine grained access controls so that users can't access data outside their scope)

### NoSQL FireStore Database Structure
![Untitled Diagram drawio (2)](https://github.com/ecg180001/CS4389_Group_Project_Online_Banking/assets/55713679/76058cbe-9d13-4617-b036-5def84ccf790)

- Users is the main collection
    - User_id is a subcollection under User
        - Accounts is a subcollection under User_id
            - Account_id is a subcollection under Accounts
                - Transactions is a subcollection under Account
                    - Transaction_id is a subcollection under Transactions


## Helpful Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Next Auth Documentation](https://next-auth.js.org/)
- [Mantine Documentation](https://mantine.dev/)
- [Firebase Documentation](https://firebase.google.com/docs)