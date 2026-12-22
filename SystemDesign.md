# System Design

### Race Conditions

* A race condition is where multiple requests interact with the same resource before the application finishes updating its state.

* Ways to mitigate this:
    * **Atomic operations**: Handle validation and state changes as a single indivisible operation, preventing other requests from interfering between these steps.
    * **Database locking**: Coordinate concurrent access to prevent multiple requests from processing the same resource simultaneously.
    * **Transactions and uniqueness constraints**: Maintain consistent database records and enforce the one-resource-per-request rule.
    * **Idempotency controls**: Ensure that repeated requests for the same logical operation do not give additional resources.