# Secure Web Development | Full-Stack Task Manager

**Vue.js · Node.js · Express · MongoDB Atlas · OAuth · AWS EC2**

A full-stack task management application developed as part of BYU's IT&C 210A/210B coursework (now CYBER 210). The project progressed from earlier web applications to a separated front end and REST API with authentication and persistent data storage.

## Architecture

```mermaid
flowchart LR
    A[User browser] --> B[Vue application]
    B --> C[Node.js / Express API]
    C --> D[MongoDB Atlas]
    C <--> E[Google OAuth]
    F[AWS EC2 / Linux] -. hosts .-> B
    F -. hosts .-> C
```

## Project work

- **Front end:** Worked with Vue components to display tasks and handle task creation, completion changes, deletion, and authentication state.
- **Back end:** Implemented and exercised REST API operations using Node.js and Express as part of the course-provided application framework.
- **Data storage:** Connected application logic to MongoDB Atlas for task persistence.
- **Authentication:** Worked with Google OAuth and session-based authentication; separated user-facing UI from server-side identity and data logic.
- **Deployment:** Worked through deployment on an AWS EC2 Linux instance, including front-end build/serving, backend process management, and configuration of the front-end/API connection.

## Engineering and security lessons

The important distinction was between application code and its deployment environment. A page loading successfully does not establish that authentication, API connectivity, and data persistence work. Troubleshooting involved checking these components separately, including configuration and cross-origin communication.

## Scope

This is a documentation-focused portfolio case study of my student coursework. The original classroom repositories are maintained separately. Instructor-provided code, assignment solutions, credentials, live endpoint details, and other students' work are intentionally not included here. This is not a claim that the application is currently hosted or that it has undergone a production security audit.
