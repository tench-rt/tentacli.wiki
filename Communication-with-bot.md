For now it is possible to give orders to bot using chat. 

To make bot following need to send message to chat (see **Config.yml**, `follow_invite` section).

Example of how bot can heal implemented inside **client/chat/handle_emote.rs** (need to use emote /healme or /helpme). Currently SPELL_ID to cast is hardcoded (priest initial heal spell), but in future (when DBC parser will be implemented) client will know which spell to cast for any class. In case of following bot will stop to finish cast. State is set using `ActionFlags::IS_CASTING`.