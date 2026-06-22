# Jest JavaScript Testing Examples

A practical guide to testing JavaScript with Jest, showcasing common testing scenarios and best practices.

## 📚 Overview

This repository contains examples of unit testing JavaScript code using [Jest](https://jestjs.io/), the popular JavaScript testing framework. It demonstrates how to test synchronous functions, asynchronous operations, and API calls.

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v14 or higher)
- npm (included with Node.js)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/pikede/test-javascript-using-jest.git
   cd test-javascript-using-jest
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### Running Tests

Run all tests in watch mode:
```bash
npm test
```

This will watch for file changes and automatically re-run tests.

## 📁 Project Structure

### `script.js` & `script.test.js`
**Testing synchronous functions**

- **`googleSearch()`**: Searches a database of websites and returns up to 3 matching results
- **Tests**: Demonstrates how to test pure functions with different inputs and edge cases

Example:
```javascript
const matches = googleSearch('cat', database);
expect(matches.length).toBeLessThanOrEqual(3);
```

### `script2.js` & `script2.test.js`
**Testing asynchronous operations**

Two approaches to fetching data from the [Star Wars API](https://swapi.py4e.com/):

- **`getPeoplePromise()`**: Uses Promise `.then()` chains
- **`getPeople()`**: Uses async/await syntax

Tests demonstrate:
- Mocking fetch requests
- Testing promises
- Testing async/await functions
- Asserting async API responses

## 🧪 Testing Examples

### Basic Function Testing
```javascript
test('googleSearch returns maximum 3 results', () => {
  const results = googleSearch('cat', database);
  expect(results.length).toBeLessThanOrEqual(3);
});
```

### Async/Await Testing
```javascript
test('getPeople fetches and returns count and results', async () => {
  const data = await getPeople(mockFetch);
  expect(data).toHaveProperty('count');
  expect(data).toHaveProperty('results');
});
```

## 📦 Dependencies

- **jest** (^30.4.2) - Testing framework
- **node-fetch** (^3.3.2) - Fetch API for Node.js

## 🛠️ Technologies Used

- **JavaScript** (CommonJS)
- **Jest** - Unit testing framework
- **Async/Await** - Modern async patterns
- **Promises** - Traditional async patterns

## 📖 Learning Resources

- [Jest Official Documentation](https://jestjs.io/)
- [Testing Library Best Practices](https://testing-library.com/)
- [JavaScript Async Patterns](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous)

## 📝 License

ISC

## 👨‍💻 Author

pikede

---

**Happy Testing!** 🎉
