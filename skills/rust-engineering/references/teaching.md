# Teaching playbook

Show a small runnable example, explain what the compiler enforces, contrast alternatives and ask the learner to predict behavior. For Java developers, distinguish GC-managed references from moves and borrows. Traits resemble interfaces in some uses but are not equivalent.

## Borrowed payload
```rust
fn payload_size(payload: &[u8]) -> usize {
    payload.len()
}
fn main() {
    let payload = vec![1_u8, 2, 3];
    assert_eq!(payload_size(&payload), 3);
    assert_eq!(payload.len(), 3);
}
```
Exercise: change the parameter to Vec<u8> and call with payload by value; predict why the second use fails. Choose ownership or borrowing based on the contract. Next model a replication outcome as an enum and handle each variant. Finally design a bounded producer-consumer flow and explain failure and shutdown before implementation.
