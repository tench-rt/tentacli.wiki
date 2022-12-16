# How it works

### Intro

Client handles two queues: input and output queue. Each packet will be put inside `input_queue` first. If client successfully pass authentication steps it will be reconnected to Realm server (so initial TCP connection will be replaced).

After connection to Realm server client will try to pass auth challenge step (Login server part). If it passed successfully client side will set up encryption (see **encryptor.rs** and **decryptor.rs**). So from this step each packet that come from server will be decrypted with `Decryptor`. And each packet that come to server will be encrypted with `Encryptor`.

All income data is handled by processors, each processor is actually bunch of handlers, that provided for specific opcode. So you can imagine Processor as group of handlers. Each handler is just action. For now there next types of actions:

```rust
pub enum HandlerOutput {
    Data(PacketOutcome),
    ConnectionRequest(String, u16),
    Freeze,
    Void,
    Drop,
}
```

So, `HandlerOutput::Data` should be used for sending packet. It accepts opcode, header and body. When this type processed, result will be sent to `output_queue` (and next it will be send to server).
`HandlerOutput::ConnectionRequest` should be used for connection, it accepts host and port (each call of it **will replace** current connection). 
`HandlerOutput::Freeze` should be used when need to stop packets handling (for example in case when wait for user input).
`HandlerOutput::Void` should be used for handlers that not need to return something. For example, when you need to parse specific response from server, init some flags, but not need to reply. `HandlerOutput::Drop` should be used to immediately drop handlers processing for current opcode (next handlers will be not processed, this way it's possible to build conditional branches of handlers).

### World enter

For now this part is handled automatically. Both realm and character are automatically selected from parsed list (will be picked first item). Since config supports settings for multiple connections, you can just describe it like:

```yml
connection_data:
  host:
    username: ""
    password: ""
    realm_name: ".*PATTERN TO FIND REALM NAME.*"

  127.0.0.1:
    username: "username"
    password: "password"
    realm_name: ".*PATTERN TO FIND REALM NAME.*"

  another.server.com:
    username: "another_user"
    password: "another_password"
    realm_name: "FULL REALM NAME"
```

where `realm_name` is parsed by regex (so you can use patterns). `Host` here can be both ip addr or domain.

### Interaction

For now client actions can be only pre-defined (so, for example you can check **client/movement/ai** or **client/chat**). So, interaction can be provided using chat commands or checking data from update packets (since client collects info about all players appeared). Pre-defined actions can be programmed inside managers (see MovementAI). So, unlike processor manager can decide when to send packets and so on.
