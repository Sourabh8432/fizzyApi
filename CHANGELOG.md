# Changelog

## [0.0.1] - 2025-05-17
### Added
- First release of `fizzy_api`.
- `ApiService` class with support for all HTTP methods.
- `ApiResponse<T>` wrapper for handling loading, success, error, timeout.
- Built-in context-based loader display for Flutter.

## [0.0.2] - 2025-05-19
### Added
- Added `showDebug` parameter to the `fizzy_api` package for enabling request and response logging.

## [0.0.3] - 2025-05-19
### Added
- Fixed bugs in `fizzy_api`.

## [0.0.4] - 2025-05-20
### Added
- Added `baseUrl`, `defaultHeaders`, `customResponseHandler`, and `customErrorHandler` to `initializeFizzyApi` to allow for global configurations.
- Made `BuildContext` optional across all API methods. If not provided, it falls back to the globally initialized `navigatorKey.currentContext`.
- Fixed an issue where the `showDebug` flag wasn't properly passed to the Dio Interceptor, resolving missing debug logs.
