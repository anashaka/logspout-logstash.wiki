Can't create issues, hence putting it here:

1. Can you provide slightly some more detailed instructions how to use your code? I have cloned the repo, copied the contents of https://github.com/gliderlabs/logspout/tree/master/custom into the directory (`cp <path>/custom/* <path>/logspout-logstash`), rebuild it and pushed it to my registry, then deployed to the swarm. Log lines are still not bundled.

2. Is it possible to use UDP just by putting 
```
package main

import (
  _ "github.com/gliderlabs/logspout/transports/udp"
)
```
into modules.go and nothing else?

3. Is `_ "github.com/udacity/logspout-logstash"` required if I just want to bundle multiline logs?

4. In your README the logstash config is accepting TCP connections, but in modules.go above udp transport is included. That's confusing.