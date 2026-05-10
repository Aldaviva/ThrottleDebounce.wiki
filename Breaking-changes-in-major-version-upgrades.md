## 3
### Retrier
- `BeforeRetry` and `IsRetryAllowed` functions now take an attempt number argument, in addition to the `Exception` argument.
- Encapsulated optional parameters in an options structs `RetryOptions` and `AsyncRetryOptions`, to make reuse simple by callers and the growing number of parameters easier to deal with for everyone.
- The default number of attempts if you specify neither `MaxAttempts` nor `MaxOverallDuration` is now infinity instead of 2.
- Attempt numbers are now `long` instead of `int`.
- Moved `Retrier` and other related types into the `ThrottleDebounce.Retry` sub-namespace and made helper types (like `Delays` and `RetryOptions`) not nested types, to make code completion on the `Retrier` class cleaner.

## 2
### Throttler and Debouncer
- They both now return a `RateLimitedAction` or `RateLimitedFunc` on which you call `Invoke()`, instead of a `DebouncedAction` or `DebouncedFunc` on which you call `Run()`.