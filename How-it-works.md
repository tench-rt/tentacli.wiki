# How it works

### Intro

After connection to Realm server client will try to pass auth challenge step. If it passed successfully client side will set up encryption (see **encryptor.rs** and **decryptor.rs**). So from this step each packet that come from server will be decrypted with `Decryptor`. And each packet that come to server will be encrypted with `Encryptor`.

All income data is handled by processors, each processor is actually bunch of handlers, that provided for specific opcode. So you can imagine Processor as group of handlers. Each handler is just action which should return result according to one of action types (see `HandlerOutput` below). For now there next action types:

```rust
pub enum HandlerOutput {
    Data(PacketOutcome),
    ConnectionRequest(String, u16),
    Freeze,
    Void,
    Drop,
}
```

Use `HandlerOutput::Data` if you want to send some packet to server(it accepts opcode, packet and packet details).

`HandlerOutput::ConnectionRequest` should be used for connection request to server, it accepts host and port, each call of it **will replace** current connection. 

`HandlerOutput::Freeze` should be used when need to stop packets handling (for example in case when wait for user input).

`HandlerOutput::Void` should be used for handlers that do not need to return something (this action type is used for consistency). 

`HandlerOutput::Drop` should be used to immediately drop handlers processing for current opcode (next handlers in list **for current opcode** will be not processed, this way it's possible to build conditional branches of handlers).

### World enter

For now this part is handled automatically. Both realm and character are automatically selected from parsed list (will be picked first item). Since config supports settings for multiple connections, you can just describe it like:

```yml
connection_data:
  host:
    account: ""
    password: ""
    realm_name: ".*PATTERN TO FIND REALM NAME.*"

  127.0.0.1:
    account: "username"
    password: "password"
    realm_name: ".*PATTERN TO FIND REALM NAME.*"

  another.server.com:
    account: "another_user"
    password: "another_password"
    realm_name: "FULL REALM NAME"
```

### Interaction

For now client actions can be only pre-defined (so, for example you can check **client/movement/ai** or **client/chat**). So, interaction can be provided using chat commands or checking data from update packets (since client collects info about all players appeared). Pre-defined actions can be programmed inside managers (see MovementAI). So, unlike processor manager can decide when to send packets and so on.
