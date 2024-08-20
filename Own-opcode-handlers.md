Since version `v11.2.0`, it has been possible to pass custom opcode processors into Tentacli. This can be done through custom features.

```rust
pub trait Feature: Send {
    fn new() -> Self where Self: Sized;
    fn set_broadcast_channel(
        &mut self,
        sender: BroadcastSender<HandlerOutput>,
        receiver: BroadcastReceiver<HandlerOutput>,
    );
    fn get_tasks(&mut self) -> AnyResult<Vec<JoinHandle<()>>>;
    fn get_login_processors(&self) -> Vec<ProcessorFunction> {
        vec![]
    }

    fn get_realm_processors(&self) -> Vec<ProcessorFunction> {
        vec![]
    }
    fn get_one_time_handler_maps(&self) -> Vec<BTreeMap<u16, ProcessorResult>> {
        vec![]
    }
}
```

The approach is the same as in Tentacli (just look at how processors and handlers are implemented).