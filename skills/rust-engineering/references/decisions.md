# Engineering decision playbook

| Situation | Preferred starting point | Review condition |
|---|---|---|
| Read-only input | &str, &[T], or &T | Own if it must outlive caller |
| Mutation | &mut T | Avoid conflicting borrows |
| Transfer | T by value | Make ownership explicit |
| Optional value | Option<T> | Avoid sentinel values |
| Recoverable failure | Result<T,E> | Preserve error semantics |
| Closed states | enum + match | Encode invalid states out |
| Open behavior | trait | Compare generic and dynamic dispatch |
| Shared ownership | Rc locally, Arc across threads when bounds permit | Mutation requires coordination |
| Threaded work | channels or synchronized state | Bound queues under overload |
| Async I/O | futures and suitable runtime | Review blocking and cancellation |

Do not reflexively add clone, 'static, locks or unsafe to appease the compiler. Clone can be justified for independent ownership. Lifetimes describe reference validity relationships, not extended object duration. Arc does not itself make mutation safe. Async is not automatically parallel. Avoid panic for expected external failures. Unsafe requires a documented, reviewed safety contract and no appropriate safe alternative.

For services and replicators (extensions beyond the book), define delivery guarantees, acknowledgment boundaries, bounded in-flight work, retries, cancellation and shutdown. Do not claim exactly-once without validating the full system contract. Choose libraries using current documentation and measured evidence.
