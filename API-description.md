## Gateway

### Retrieving Gateway details by MAC address

End-point description

|End point |Method |Returns|
|---------|--------|------|
|/gateways/[mac address]| GET | MAC Address, Account, Gateway ID, User ID, RTPIP ID|

Comments

Used in polling_svr to retrieve the gateway details before handling commands.

### Sending command to a Gateway

End-point description

|End point |Method |Returns|
|---------|--------|------|
|/gateways/[id]/commands/[cmdid, action, sent, result, submissiontime, gwid]| POST | OK / NOK |
|/gateways/[id]/commands/| GET| action, cmdid |
