## Tech Stack

### Backend & Frontend:

- TypeScript
- Prettier
- GraphQL Code Generator
- Conventional Commits

### Backend:

- SQLite
- Prisma ORM
- Apollo Server V4

### Frontend:

- React
- Vite
- ESLint
- TanStack Query
- Local/SessionStorage & PreReact Signals

### Tests:

- End to End: Cypress
- General: Vitest

---

### TypeScript

The entire project is written in TypeScript due in part to the following reasons:

1. **Strict Type Checking:**

- **Error Reduction:** TypeScript helps in catching errors early in the development process by enforcing strict type checking. This reduces the likelihood of runtime errors, especially when dealing with complex data structures required in a full-stack system.
- **Integration with GraphQL:** When using GraphQL, consistent type handling is crucial. TypeScript ensures that the data structures and types used in frontend and backend align with the types defined in the GraphQL-schemas.

2. **Improved Readability and Maintenance** (kanskje omformuler denne)

- **Self-documenting:** Types defined in TypeScript act as documentation, which is particularly important in projects where understanding and documentation of the code are crucial, such as in a student project.

3. **Developer Productivity**

- **IntelliSense and Auto-completion:** Modern code editors, like VSCode, can offer better auto-completion and code suggestions based on TypeScript types, enhancing developer productivity. This also helps GitHub Copilot give better answers to questions.
- **Refactoring:** TypeScript makes it safer to perform major refactoring, as it helps to identify potential issues when the codebase changes.

4. **Sustainability and Integration**

- **Efficient Code:** TypeScript can contribute to writing more efficient and less bulky code, which is important for sustainable web development by reducing load times and resource use.
- **Integration with Other Technologies:** TypeScript integrates well with other technologies used in the project, such as React, state management, Apollo server, GraphQL and all of our other dependencies.

---

### Prettier

- **Uniform Style:** Prettier ensures that all code follows a consistent style, regardless of who writes it. This uniformity is vital in team projects, as it makes it easier to read and understand other developers' code.
- **Automated Formatting:** With Prettier, developers don't need to worry about manually formatting their code. It automates this process, allowing developers to focus on the logic and functionality of the application.
- **Reduced Merge Conflicts:** By standardizing code formatting, Prettier can significantly reduce merge conflicts related to styling differences. This is particularly important in projects with multiple contributors.
- **Configurable Options:** While Prettier provides a default style that works well for most projects, it also offers options to customize formatting rules to align with specific project needs or team preferences, and our team has configured prettier to our liking.

---

### GraphQL Code Generator

GraphQL Code Generator is a powerful tool that significantly enhances the development experience when working with GraphQL, especially in projects like this one. It automatically generates code based on GraphQL schemas and operations, bringing numerous benefits to the development process.

#### Automatic Type Generation:

- **Easily-available types:** Developers can access types of objects by hovering over them. This significantly reduces time spent console-logging objects trying to figure out their structure.
- **Type-Safe Development:** GraphQL Code Generator creates TypeScript types (interfaces or types) from our GraphQL schemas. This ensures type-safety across the application, reducing bugs and improving developer experience.
- **Sync with Backend:** Whenever the GraphQL schema changes, the generator updates the corresponding types, ensuring that the frontend remains in sync with the backend.

#### Enhances Productivity with Improved Code Quality and Consistency:

- **Reduced Boilerplate:** Developers don’t need to write repetitive and boilerplate code for defining types and queries, as the tool automates these tasks.
- **Quick Iteration:** Changes in GraphQL schemas or queries can be quickly reflected in the codebase, speeding up the development and iteration process.
- **Consistent Codebase:** Automatically generated code maintains consistency across the project.
- **Error Reduction:** By generating code based on the schema, it reduces the risk of human error in manually writing types and queries.

---

### Conventional Commits

Conventional Commits is a VSCode-extension that ensures consistency in commit-messages by forcing developers to use the same format every time. This ensures greater readability and makes commits more understandable. It also encourages more thoughtful and incremental commits rather than ultra-small commits with non-descriptive titles.

---

### SQLite

- We chose SQLite because of the requirement of having a local database and not being able to use third-party database services such as Firebase, Supabase or similar. SQLite is also better suited for small databases than MySQL. This makes SQLite a good choice for reproducibility as it is not dependent on external services, which makes it easy to test the code in the VM or by running it locally.
- In addition, all group members had experience with SQLite, making the process of designing, creating and filling the database relatively easy (this was also enhanced with the Prisma ORM).
- Our Database contains over 260 000 movies. We also added posters to every movie that our API (omdbapi) could provide a poster for. The database also stores users' account-info like e-mail, username and passwords (hashed). Users can also create custom libraries and fill them with movies, as well as add movies to favorites. Users are also able to delete all data associated with their account (libraries and favorites), plus the entire account, this to comply with GDPR-laws in the EU.

---

### Prisma ORM

Prisma is an open-source database toolkit and ORM (Object-Relational Mapping) for Node.js and TypeScript. In our backend, Prisma is used for connecting user requests to our database with resolvers. This prevents us having to write our own SQL-code as Prisma acts like an interface. Prisma also integrates well with TypeScript and GraphQL Code Generator.

---

### Apollo Server V4

Our backend runs on an Apollo Server version 4. This is a lightweight server solution that is easily configurable. The Apollo Server we are running uses our own custom type definitions (GraphQL Schemas), resolvers and is connected to our database via an input-argument called Context, which gives access to the database through Prisma. Version 4 of Apollo reduces the amount of boilerplate code compared to version 3. Apollo is also designed to have native support for GraphQL, which makes the development process a lot smoother. Apollo also provides a graphical UI for viewing the content of our database with Prisma Studio. This has helped us on many occasions to identify the effect our scripts had on the database and spot potential errors sooner.

---

### React

1. Component-Based Architecture

- **Reusable Components:** React's component-based structure allows for creating reusable UI components, leading to more manageable and maintainable code.
- **Isolation:** Components encapsulate/contain their own state and logic, which can simplify debugging and development.

2. Virtual DOM

- **Performance:** React's Virtual DOM optimizes rendering and provides efficient updates of the UI, enhancing performance, especially for dynamic content.
- **Minimal DOM Manipulation:** Since direct manipulation of the DOM is expensive performance-wise, React's diffing algorithm (used to update UI) minimizes this manipulation by updating only what's necessary, which means we are spared from doing this tedious and unnecessary work ourselves.

3. Ecosystem

- **Rich Ecosystem:** React has a vast ecosystem with numerous libraries, tools, and extensions, such as React Router for navigation, TanStack Query (formerly React Query) for API's, and many others.
- **Community Support:** A large community means abundant resources, tutorials, forums, and third-party tools, making it easier to find solutions to problems and learn best practices.

---

### Vite

Vite is our frontend build and run tool. Its "Instant server start"-feature does just that, starts instantly, significantly speeding up the development process.

- Its Hot Module Replacement (HMR)-feature, offers fast hot module replacement, which means changes you make in the code are reflected immediately in the browser without a full page reload.
- Vite made it easy for us to create a custom script (setupViteConfig.ts) for fetching the clients IP-address upon startup and displaying a link to a server running on the clients network. This helps users test our app on mobile when running it locally.

---

### ESLint

ESLint is used in this project to make sure all code follows the same pattern, and is fully integrated with Prettier. It also prevents unsafe value assignments and accesses, eliminating errors that could crash the site should an edge-case occur. ESLint can also be configured with an attribute "extend" where linting-support for other libraries such as react-hooks and prettier can be added.

---

### TanStack Query

TanStack Query is an easy to use powerful asynchronous state management tool for TS/JS, React and more. It automates a lot of things related to fetching, refetching, updating as well as caching of queries. It handles all our client side interactions with the server, and reduces the strain on the network considerably by caching, avoiding unnecessary queries and thus saving power.

---

### Local/Session-Storage & PreReact Signals

For state management in this project we are using TanStack Query as mentioned above, Local/Session-Storage and PreReact Signals. In our application the different management tools serve different use cases. TanStack Query is used for everything that has to do with API's, as mentioned above. PreReact Signals are used for most state management across components and pages, since it automatically passes updated values to all instances of itself in different components/pages, which eliminates the need for passing props between components. The Local/Session-Storage in our project is used for saving a users login-status/user-info as well their choices like the entered search and selected sorting and filter-values in a session or between different browser-windows.

### Testing

We have used cypress for end to end tests. Generall unittesting is done with Vitest. You can read more about testing [here](https://gitlab.stud.idi.ntnu.no/it2810-h23/Team-29/prosjekt-2/-/wikis/Testing).