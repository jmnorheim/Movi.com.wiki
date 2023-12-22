# Unit tests frontend

We have written unit tests for the frontend using Vitest. For each component, we created a test file, defined its test cases, and used the expect function to set expected outcomes based on props or states. In addition we used mocking to prevent fetching real data during testing. This was done by creating dummy data specifically for test scenarios. This approach ensures that individual components function correctly in isolation.

Test coverage for unit tests in frontend:
![image](uploads/3f31ea19d2ab1b307ecb6f32896efb0d/image.png)
![image](uploads/0573d06e82068bc626efa6611cc25efe/image.png)


# Snaphot tests

We used snapshot tests to capture a "snapshot" of a UI component to detect unexpected changes over time. This is particularly useful in ensuring that UI components do not unintentionally change across different code versions.

How we implemented it:

```javascript
/**
 * Snapshot test for ProfilePage component.
 */
test('ProfilePage snapshot', () => {
  const { asFragment } = render(<ProfilePage />);
  expect(asFragment()).toMatchSnapshot();
});
```

# Unit tests backend

We have written unit tests for the backend using Vitest. This is done to ensure reliability and functionality of the server-side components. Our focus in backend was to test the resolvers and the similarity calculation within recommended.ts.

Test coverage for unit tests in backend: ![image](uploads/20d9b9d020ae6d49b275a252615cfc7f/image.png)

# API testing

To test the API, we have done some manual testing on the Apollo server. Here, we have executed various queries with different input arguments to verify that the API is functioning as it should.

# End to end testing

We have written end to end tests for the project using Cypress. This is done to test the complete flow of the application from start to finish. It ensures that implemented components work well together.

We have conducted tests across all pages, focusing on functionalities we consider most critical. This includes, for instance, creating and deleting a user, logging in and out,  interactions with the library feature such as creating and deleting a library as well as searching and sorting on the home-page. 