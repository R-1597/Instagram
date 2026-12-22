##  Project Journey

### 1. Why I Chose This Problem

I chose to build InstaSpace to understand how real-world social media platforms work beyond their user interfaces. Social media applications involve several important backend engineering challenges, including authentication, media management, user relationships, data consistency, security, and scalable API design.

The goal was to build a functional full-stack social media platform while gaining practical experience in designing and deploying production-oriented applications.

### 2. How Requirements Were Gathered

I identified the essential workflows of a social media platform and broke them down into functional requirements.

- **User Management:** Registration, login, authentication, and profile management.
- **Social Interactions:** Follow and unfollow users, like posts, and manage relationships.
- **Content Management:** Create, retrieve, and delete posts with media uploads.
- **Discovery:** Search for users and explore relevant content.
- **Security:** Password hashing, JWT authentication, request validation, and protected routes.
- **Deployment:** Host the frontend and backend separately and integrate cloud-based media storage.

Requirements were translated into individual development stages, API endpoints, and test cases.

### 3. Approach and Trade-offs

I selected the MERN stack to build a JavaScript-based full-stack application.

| Technology | Purpose | Engineering Reason |
|---|---|---|
| React | Frontend | Component-based and maintainable UI |
| Node.js & Express | Backend | Lightweight API development |
| MongoDB & Mongoose | Database | Flexible document-based data modelling |
| JWT | Authentication | Stateless access-token authentication |
| bcrypt | Password Security | Secure password hashing |
| Cloudinary | Media Storage | Dedicated image upload and delivery |
| Zod | Validation | Structured request validation |

**Important trade-offs:**

- Used JWT-based authentication to avoid maintaining server-side sessions.
- Used Cloudinary instead of storing media files directly on the application server.
- Separated frontend and backend deployments to allow independent development and deployment.
- Implemented features incrementally rather than introducing unnecessary architectural complexity.
- Used MongoDB references for relationships between users and posts where appropriate.

### 4. Key Engineering Decisions

- Implemented password hashing and JWT-based authentication.
- Added token versioning to support token invalidation after password changes.
- Enforced authorization checks for protected operations.
- Implemented ownership validation before allowing users to delete their posts.
- Integrated Cloudinary for media uploads and cleanup.
- Added request validation and security middleware.
- Organized backend functionality into models, controllers, routes, and middleware.
- Deployed the frontend using Cloudflare Pages and the backend using Render.

### 5. What Changed After Testing and Feedback

Testing was an important part of the development process. I used API test scripts and manual verification to identify and resolve issues throughout implementation.

- Fixed authentication and authorization issues discovered during API testing.
- Improved follow/unfollow functionality after resolving initial authorization failures.
- Added media verification to reject invalid upload requests.
- Improved account security through token versioning and password-change handling.
- Verified post creation, retrieval, deletion, and media cleanup workflows.
- Refined deployment configuration and environment-variable handling.
- Kept email verification optional until a verified sending domain is configured, allowing the existing registration and login experience to continue.

The project evolved through iterative development, testing, debugging, and deployment rather than being built as a single implementation.

---

**What I Learned**

Building InstaSpace helped me understand how frontend and backend systems work together, how to design secure APIs, how to manage relationships in MongoDB, and how to deploy and maintain a full-stack application. It also strengthened my understanding of backend engineering decisions involving security, maintainability, performance, and reliability.
