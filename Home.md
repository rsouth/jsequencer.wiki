Welcome to the sequencer wiki!

# Grammar

Describes the currently supported grammar. In future this will need to show from which version a token is available.

## Header / Metadata

`:title My Title` adds a title

`:author Author Name` adds an author name

`:date` adds the current date

`:fontsize 16` sets the rendering font size to 16

## Messages

`Client -> Server`
Indicates flow from Client to Server

`Server -> Client`
Indicates flow from Server to Client

`Client -> Server: Request`
Notes that the message from `Client` to `Server` is a `Request`

`Server -> Client: Response`
Notes that the message from `Server` to `Client` is a `Response`

`Server -> Server: Thinking...`
Self-referential interaction with `Server`