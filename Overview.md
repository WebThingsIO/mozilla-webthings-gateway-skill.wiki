- User adds Mozilla WebThings Gateway skill to their Mycroft device through home.mycroft.ai
- User clicks the configure button on that skill in the Mycroft web interface
- User clicks the button to authorize with their local gateway in the skill's configuration
- Browser opens a popup of `https://mozilla-iot.github.io/oauth-proxy/?client_id=mycroft[... lots more text]`
- User inputs their gateway url into this page, gets directed to `https://their-gateway.mozilla-iot.org/oauth/authorize?client_id=mycroft[... more text]`
- User completes the OAuth flow on their gateway, choosing which things they want to share then clicking Allow
- Gateway sends a token to Mycroft which is then associated with the skill
- User can now use the skill and say things like "Hey Mycroft, turn on the kitchen light"


### Important tidbits
- The only services we provide in this are `https://mozilla-iot.github.io/oauth-proxy/` and the tunneling service.
- The only thing associated with the skill is the token because the token encodes which gateway Mycroft should talk to
- The skill also enables users who opt out of the tunneling service to configure everything manually