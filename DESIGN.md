# PA2 Design — ETP-T

_One to two pages. Short, specific answers beat long general ones. Every section
should be true of the code you submit. Delete these italic prompts when you write._

## 1. Architecture

_Which file holds the segment codec, which holds the transport, and what calls
what. Where is the one loop that waits for a datagram or a timer? Which state
does a connection keep for sending, and which for receiving?_

ETPT.py is the file holding the segment codec.  It holds all the constants, like checksum, encode, and decode.
Transport_etpt.py is the transport (naturally).  In adherance to the spec, its the only file with sockets.
The programs you gave me, etpt-send, and etpt-recv call the functions listen, accept, connect, send_all, recv_exact, close, set_window, stats.
Very important: Those functions call two helpers, _send_new for new syns data or fin segs, and _step.
Our big loop is _step.  It waits for a datagram, transmission timer, or a deadline.
Then it can handle whatever happens as a result (decoding and counting bad data, most importantly).
Everything is just a loop around _step, basically.
## 2. Segments and the checksum

_How you build and check a segment. Where the checks of Specification §6.1
happen, and in what order. How you tested your checksum before you trusted it._

etpt.encode is the part that packs the header with struct format !BBHIIHH?
Version is 1.  Reserved is 0.  Length is len(payload).  Packed once with checksum = 0.
Then it computes the checksum over the header + payload, then packs one more time with the real value and attachse the payload.
Checksum is RFC 1071.
The 6.1 checks happen in etpt.decode.  Shorter than 16 bytes raises an invalidity 'short'.  A checksum that isnt 0 is an invalidity 'checksum'
If version isnt 1, if length isnt 1024, or if length is not = to size - 16 then its an invalidity 'header'.
I tested my checksum on the worked examples in the spec I was given.  Everything was correct when I ran it over those examples.

## 3. The sender: window, timer, Go-Back-N

_How the window opens and slides. When the timer starts, restarts and stops.
What exactly happens on a timeout. What happens to an ACK that is old, repeated
or corrupted._

Send_all sends data in 1024 byte segments and keeps sending when we have less than W outstanding, calculated with (snd_next -base < W)
Every ACK that increases base will free slots for the loop to then fill.  When all acked, return.
The timer starts when a seg is sent and timer isn't running.  When ack advances base it restarts when outstanding and stops if we're done.
All segs are resent in order, as per GBN, labeled as resent, then we double RTO.  If 8 timeouts happen and we make no progress then we just transportError instead.
Ack values between base and snd next are used.  A corrupted ack will fail the checksum in decode.
If a seg is lost then receiver will keep acking that seg and the repeats are ignored.  On a timeout k is resent with everything after it.

## 4. The retransmission timeout

_How you compute SRTT, RTTVAR and RTO. Which segments give RTT samples and which
do not (Karn), and how you know. How the RTO behaves after a timeout._

When ack advances base all the way to a, take an RTT sample. now - first send time of last seg before a.
All unacked entries have a resent flag set when timeouts resend the seg.  That is Karn.
The first sample sets SRTT to R and RTTVAR to half of R.  All the later samples update RTTVAR then SRTT.
The sample is taken before the timer starts aagin, so the new timer uses the new RTO respectively.
In the event of a timeout, the RYO will double until a valid, non resent sample fixes it.
I know it works because S10 passes.
## 5. The receiver

_In-order delivery, cumulative ACKs, and what you do with duplicates and
out-of-order segments (discard or buffer — say which, and why)._

All syns, data, or fins are compared with rcv_eext.
SEQ = then its delivered
SEQ < then duplicate
SEQ > then out of order
All 3 cases the rec immediately sends an pack carrying rcv next.  
We discard because its easier to code than a buffer.
## 6. Opening and closing

_SYN and its ACK; FIN in each direction; the linger. What goes wrong if a SYN,
a FIN or the last ACK is lost, and how your code copes. Name one weakness of
starting every connection at segment 0, and who could exploit it._

Connect sends syn and loops upon _step until its ACKed.  Then accept loops until a syn arrives.
Close sends a fin as our next seq and resends until ACKED.  Wait 10 seconds for the peer's FIN, 'linger' for an extra 2, then close the socket.

Upon a loss of either a SYN or a syn's ack, the syn is resent on timeout, up to 9 times.
If a fin or its ack lost, the fin is resent until acked, and the peer reacks every dupe.
If the very last ACK happens to be lost, the receiver resends its FIN and the lingering(!) sender acks it again.
If we always start at segment 0, that is predictable.  Anyone sending UDP to an endpoint knowing the peer's address can inject their own segs.

## 7. Toward the project

_In the project your PA1 ETP/1 client and server run over this transport. What
already works in both directions, and what you would still have to change? Name
one thing your PA1 code assumed about TCP that ETP-T does differently._

Client wont need to change at all, _step handles both ACK and the data associated so everything is buffered with servers reply.
Server would probably have to change a lot since my server code starts a thread for each session.
With what I have here a listener is the only connection so another accept would return immediately and make threads share a socket.
I'm not entirely sure what would need to change (demultiplexing?).
For TCP assumptions, the server assumes an accept hands a new connection while listener stays open, and UDP doesn't have to do that.

## 8. Testing

_What did you test beyond `make check`? How? Name one bug your testing found,
how you found it, and the fix._

A little.  I cross referenced my checksum with the examples in the spec to catch anything wrong with it, and adjusted until it matched.
For the encode, with Claude's help, we got a little one line check going to see if my code was correct and that it reproduced an example data segment.
python3 -c "import etpt; p=bytes.fromhex('00 00 00 00 00 00 00 0b 47 6f 20 45 61 67 6c 65 73 21 0a'); print(etpt.encode(etpt.ACK,1,1,p).hex(' '))"
