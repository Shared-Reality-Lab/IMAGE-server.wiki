*IMPORTANT: This protocol is not used in practice and this page will eventually be updated to what is actually used for communications between handlers and SuperCollider over OSC.*

# OSC Protocol for Services

OSC isn't a reliable protocol, especially when used over UDP. It's also the best
option we have when using SuperCollider. This describes a possible protocol we
can use on top of OSC to ensure slightly more reliability based on acknowledgements (ACKs) and retries.

## Example Communication

![Example of communication between a handler and SuperCollider service over OSC. Mainly it shows that all requests and responses must be ACKed and those messages have IDs, possibly sequential.](./resource/exseq.png)

The above figure shows an annotated example of how communication between a handler and service could proceed. A specific rendering task can be requested with a specific ID.
Upon receipt of a new request, the service responds with an ACK (`/status/ack`).
However upon receipt of a previously handled request, an ACK is resent with no new process started.

Status messages, whether an error (`/status/error`) or not (`/status/ok`) also have their own IDs and must be ACKed.
If an ACK is not received by the service, it will assume the status wasn't properly received and resend it.

## Message Sending

Each time a non-ACK message is sent, an ACK is eventually expected in a certain amount of time.
If an ACK is not received, the  message is resent a finite number of times.
This process is shown below.

![Example message retry loop for non-ACK messages.](./resource/sendproto.png)

## SuperCollider OSC Behavior

![Basic pathway for message handling on the SuperCollider Service to achieve behavior described above.](./resource/fullrecv.png)

The SuperCollider service may act in a way somewhat like this. This will require a list of IDs to be maintained for some amount of time. This can probably be done
by sender address and port with a relatively short time before it is ignores.

Note that these requests may take some time (on the order of seconds) and since SuperCollider appears not to have excellent error handling capabilities (and some bugs have already been encountered), it might just crash.
As such before a request times out on the handler, it should attempt to get the status
from SuperCollider.
A message like `/status/ping ID` can be sent to check if a message with that ID is being handled by SuperCollider. If the process has crashed and restarted, it will not have a record in the program and can negatively acknowledged (`/status/nack ID`).
If the entire container has crashed and there is no longer a receiver, no response for this will be received and after a predetermined number of retries, the handler will conclude the service is now unreachable.
