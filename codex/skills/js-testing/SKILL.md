---
name: js-testing
description: Use when writing, extending, reviewing, or refactoring JavaScript or TypeScript unit and integration tests, including React component and hook tests, test-driven development, and bug regressions.
---

# JavaScript and TypeScript Testing

Test observable behavior through public entry points. Keep the dependencies that participate in the behavior real, and verify that the tests catch the regressions they claim to cover.

## Choose scenarios

Read the requirements, nearby tests, runner configuration, and shared setup. Reuse the project's runner, render helpers, providers, fixtures, and network interception.

Map each meaningful branch to an expected result and an existing or new test. Include errors, boundary inputs, loading, empty states, or cancellation when they change the public outcome. Use unit tests for focused contracts such as validation rules and use integration tests for interactions between components, providers, and clients. Test detailed input variations at the unit level and check that the UI actually applies the rule. Use branch coverage, when available, to investigate gaps and follow the project's thresholds.

Name the behavior and expected outcome. Keep the action and key assertions visible in each test. Share setup and fixture builders, and use table-driven cases for inputs that follow the same assertion pattern. Initialize mutable state per test and restore changes to timers, globals, and request handlers.

## Set dependency boundaries

Render the real components, hooks, and providers that implement the scenario, including imported UI packages. Start with the project's usual render setup. For an environment limitation, identify the missing capability and use the smallest shim that preserves the behavior under test. If the scenario depends on behavior the runner cannot reproduce, identify the gap and use a supported environment when available.

Control external effects at their boundary. For example, intercept HTTP with the existing harness and keep the client and state updates real. Stub a logging sink when logging is incidental. If a substantial substitute is necessary, record why and what behavior still needs coverage.

## Exercise and observe React behavior

Use role and accessible name or a field label for interactions. Scope queries to the relevant dialog, row, or region when names repeat. Use visible text when the copy itself matters. Use a stable test attribute such as `data-testid` when semantic queries are unsuitable or the project requires one. Follow the project's naming convention and avoid selectors tied to CSS classes, DOM position, or incidental text fragments.

Use the project's user-interaction helpers, such as Testing Library's `user-event`. Await the observable change with an async query or disappearance helper. Use controlled timers when timing itself is part of the contract.

For account deletion, open the real dialog from the header. Check that cancel closes it without sending a request, a rejected response keeps the account visible and shows an error, and success removes the account from the view. Intercept the request at the HTTP boundary so each outcome exercises the real integration.

## Verify before reporting

For a review-only request, assess the suite and report findings within the requested scope. Use the checks below when delivering test changes.

- In TDD, run the focused test before implementation and confirm it fails for the expected behavior. For a bug regression, reproduce the bug with the test before fixing it.
- When adding coverage to working code, verify sensitivity for the key new scenario. Use existing mutation tooling or a small reversible behavior change on an isolated copy or safely scoped edit. For example, disconnect the dialog's open handler and confirm the test fails because the dialog stays closed. Restore only the temporary change. If a safe check is unavailable, state the reason.
- Run the focused tests and the related suite with the project's commands after restoring any temporary changes. Report the scenarios covered, significant substitutions, the observed regression failure, actual run results, and any remaining gaps.

Reference practices: [Testing Library query priority](https://testing-library.com/docs/queries/about/#priority) · [Unit Testing](https://abseil.io/resources/swe-book/html/ch12.html) · [Test Doubles](https://abseil.io/resources/swe-book/html/ch13.html)
