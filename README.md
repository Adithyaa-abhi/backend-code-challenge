# .NET 8 Backend Code Challenge

This repository contains the completed solution for the .NET 8 Backend Code Challenge covering Tasks 1, 2, and 3.

## Task 1 - CRUD Endpoints
- Created `MessagesController` to handle message operations.
- Implemented API endpoints for:
  - Get all messages
  - Get message by ID
  - Create a message
  - Update a message
  - Delete a message
- Used an in-memory repository to store messages temporarily.

## Task 2 - Business Logic Layer
- Added `MessageLogic` class with validation rules.
- Prevents duplicate message titles.
- Validates content length between 10 and 1000 characters.
- Handles inactive and non-existing messages properly.
- Introduced `Result` types such as Success, Created, Conflict, ValidationError, and NotFound.

## Task 3 - Unit Testing
- Created a new project `CodeChallenge.Tests` using:
  - xUnit for unit testing
  - Moq for mocking repositories
  - FluentAssertions for clean assertions
- Tests included:
  - Successful message creation
  - Duplicate title conflict
  - Invalid content validation
  - Update non-existing message
  - Update inactive message
  - Delete non-existing message

To run the tests:
```bash
dotnet test CodeChallenge.Tests/CodeChallenge.Tests.csproj
