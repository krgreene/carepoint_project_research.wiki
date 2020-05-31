## What is TDD and how does it differ from BDD

TDD or Test-Driven Development is a form of unit testing which focuses on developing automated test cases before writing application code. Code is only rewritten if it fails the test.

BDD or Behavior-Driven Development is a form of acceptance testing which focuses on the overall behavior of the software and whether it conforms to the software requirements.

While TDD may be restricted to developers and testers, BDD involves the client and end users, being dependent on user stories and feedback. As such, TDD is generally written directly in a programming language syntax while BDD is written in natural language to help foster communication with the client. Both forms of testing follow the 'test first' methodology and can be implemented together in a project to help produce better software.

Sources:

https://www.guru99.com/test-driven-development.html

https://blog.testlodge.com/tdd-vs-bdd/

https://cucumber.io/blog/bdd/bdd-vs-tdd/

https://www.toptal.com/freelance/your-boss-won-t-appreciate-tdd-try-bdd



## Differences between JavaScript testing tools Jest, Mocha and Enzyme

Enzyme is a JavaScript utility for testing React Components with support for React Hooks. Enzyme is compatible with testing frameworks such Jest and Mocha. It supports full and shallow rendering.

Jest is a JavaScript testing library. It supports snapshots, assertions, parallelization, testing of async functions and mocking. Apps created with `create-react-app` already have support for Jest.

Mocha is a framework for unit tests which runs in the browser and on Node.js.

Sources:

https://enzymejs.github.io/enzyme/

https://mochajs.org/

https://jestjs.io/en/


## Using React Testing Library
Like Jest, React Testing Library is included in the `create-react-app` setup. The functionality of both libraries can be combined. Testing Library does not provide access to a component's internal API, therefore, tests do not break when internal implementation details change. This is an example of BDD.

Below is a simple implementation of a test script which checks that a title and map element are rendered, then checks the result of clicking the map. Elements to be retrieved by id are tagged with the `data-testid` property.

``` JavaScript
import React from 'react';
import { render, fireEvent } from '@testing-library/react';
import App from './App';

describe('App', () => {

  test('renders the map title on the page', () => {
    const { getByText } = render(<App />);
    expect(getByText(/The UWI Cave Hill/g)).toBeInTheDocument();
  });

  test('renders the map component', () => {
    const { getByTestId } = render(<App />);
    expect(getByTestId('map-div')).toBeInTheDocument();
  });

  test('renders map attribution', () => {
    const { getByText } = render(<App />);
    expect(getByText(/OpenStreetMap/g)).toBeInTheDocument();
  });

  test('displays latlng when the map is clicked', () => {
    const { getByTestId, getByText } = render(<App />);
    fireEvent.click(getByTestId('map-div'));
    expect(getByText(/^LatLng\(13.[\d]*, -59.[\d]*\)$/g)).toBeInTheDocument();
    // regex exact quantifiers {6} do not work
  });

});
```

Tests are executed by running `npm test`


Sources:

https://testing-library.com/docs/react-testing-library/intro

https://blog.logrocket.com/comparing-react-testing-libraries/

https://medium.com/javascript-in-plain-english/i-tested-a-react-app-with-jest-testing-library-and-cypress-here-are-the-differences-3192eae03850