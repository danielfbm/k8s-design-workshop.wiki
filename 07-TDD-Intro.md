What is TDD? 

> Test-driven development (TDD) is a software development process that relies on the repetition of a very short development cycle: requirements are turned into very specific test cases, then the software is improved so that the tests pass

[*Original source*](https://en.wikipedia.org/wiki/Test-driven_development
)

![TDD](https://en.wikipedia.org/wiki/Test-driven_development#/media/File:TDD_Global_Lifecycle.png)


## Best Practices
- Keep the unit small
- Test structure：
  - Setup
  - Execution
  - Validation
  - Cleanup
- Avoid：
  - Test cases depending on system state or previous tests
  - Dependencies between test cases
  - Testing implementation details
  - Slow running tests

## Benefits

- Improved productivity
- Great for Continuous Integration
- Reduces need to debug
- More confidence to deliver
- Easier refactoring
- More modular code


## TDD / ATDD / BDD?

| item | TDD | ATDD | BDD |
|------|-----|------|-----|
| **focus** | units | business acceptance | behaviour |
| **usage** | CI / Automated tests | Acceptance of a *delivery*, can be tested manually | Automated tests / Integration tests / E2E |
| **objective** | Test of units of code | Product Owners, Dev, Tests communication | Design to user a more natural language, it is heavily used in regression tests |
