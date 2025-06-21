## 3
### Retrier
- `BeforeRetry` function now takes two arguments:
    1. the attempt number of the next execution (starting from 1)
    1. the exception that caused the retry
- Encapsulated optional parameters in an options struct `Retrier.Options`, to make reuse simple by callers and the growing number of parameters easier to deal with for everyone.
- The default number of attempts if you specify neither `MaxAttempts` nor `MaxOverallDuration` is now infinity instead of 2.

## 2
### Throttler and Debouncer
- They both now return a `RateLimitedAction` or `RateLimitedFunc` on which you call `Invoke()`, instead of a `DebouncedAction` or `DebouncedFunc` on which you call `Run()`.