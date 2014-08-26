Every message is serialized to a sequence of at least six blobs of bytes:

```
[
    b'u-u-i-d',         # Zmq identity(ies)
    b'<IDS|MSG>',       # delimiter
    b'baddad42',        # HMAC signature
    b'{header}',        # Serialized header dict
    b'{parent_header}', # Serialized parent header dict
    b'{metadata}',      # Serialized metadata dict
    b'{content}',       # Serialized content dict
    b'blob',            # extra raw data buffer(s)
    ...
]
```

When the binary blobs are converted back to a string, the are in the format of a JSON string. Details of each message are as follows:

* **ZMQ Identity and Delimiter**
 * The front of the message is the ZeroMQ routing prefix, which can be zero or more socket identities. This is every piece of the message prior to the delimiter key <IDS|MSG>.
* **HMAC**
 * After the delimiter, the HMAC signature is delivered. IErlang does not currently use this.
* **Header**
 * Next, is the header dictionary which contains information about the request, such as:
    
    ```
    Message ID
    Message Type
    Session
    Username
    ```
* **Parent Header**
 * Contains the same fields as “header” and is used when replying to a message. It lets IPython know what message the kernel is replying to. 
* **Metadata**
 * Contains any additional information that is needed.
* **Content**
 * Contains the important information regarding the message. For example, with the execute_request it will contain the code that is to be executed.


