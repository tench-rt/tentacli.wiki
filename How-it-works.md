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

### Realm and Character selecting

You can configure to handle this automatically or manually. In case you want it to autoselect the character and(or) realm, you need to edit proper settings under `autoselect` section in config. For manual just keep `realm_name` and `character_name` as empty strings. Each host section in config supports multiple account sets, actually it's a dictionary. Example:

```yml
connection_data:
  127.0.0.1:
    account_name:
        password: "safe_password"
        autoselect:
            realm_name: ".*STRING OR REGEX PATTERN TO FIND REALM NAME.*"
            character_name: ".*STRING OR REGEX PATTERN TO FIND CHARACTER NAME.*"

    another_account_name:
        password: "safe_password"
        autoselect:
            realm_name: ".*STRING OR REGEX PATTERN TO FIND REALM NAME.*"
            character_name: ".*STRING OR REGEX PATTERN TO FIND CHARACTER NAME.*"

  another.server.com:
    account_name:
        password: "safe_password"
        autoselect:
            realm_name: ""
            character_name: ""
```

### Extending
You can use own features list to extend existing tentacli functionality (and even run multiple tentaclis and connect them using common broadcast channel). Example:

```rust
use async_broadcast::{Sender as BroadcastSender, Receiver as BroadcastReceiver, broadcast};
use tokio::task::JoinHandle;

use tentacli::{Client, RunOptions, Feature, HandlerOutput};
use crate::{Client, RunOptions};

#[tokio::main]
async fn main() {
    let (query_sender, query_receiver) = broadcast::<HandlerOutput>(100);

    pub struct MyFeature {
        _receiver: BroadcastReceiver<HandlerOutput>,
        _sender: BroadcastSender<HandlerOutput>,
    }

    impl Feature for MyFeature {
        fn new(
            sender: BroadcastSender<HandlerOutput>,
            receiver: BroadcastReceiver<HandlerOutput>
        ) -> Self where Self: Sized {
            Self {
                _receiver: receiver,
                _sender: sender,
            }
        }

        fn get_tasks(&mut self) -> Vec<JoinHandle<()>> {
            let mut receiver = self._receiver.clone();

            let handle_smth = || {
                tokio::spawn(async move {
                    loop {
                        if let Ok(output) = receiver.recv().await {
                            match output {
                                HandlerOutput::SuccessMessage(message, _) => {
                                    println!("{}", message);
                                },
                                _ => {},
                            }
                        }
                    }
                })
            };

            vec![handle_smth()]
        }
    }

    let options = RunOptions {
        external_channel: Some((query_sender.clone(), query_receiver.clone())),
        external_features: vec![Box::new(MyFeature::new(query_sender, query_receiver))],
        account: "account_name",
        config_path: "./dir/another_dir/ConfigFileName.yml",
        dotenv_path: "./path/to/.env"
    };

    Client::new().run(options).await?;
}
```