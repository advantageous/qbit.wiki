
QBit uses JSON and ASCII to form a wire protocol for sending messages in batches.

# DRAFT


## Motivation

QBit desires to be a cross platform microservice lib. This means that clients can/should/will be 
written in other languages. QBit supports REST/JSON however, there are speed limitations assocaited with
request reply protocols like HTTP. Microservice uses REST/JSON as a great cross-platform multi-lingual 
service delivery which embraces polylingual/polyglot development. 


QBit does not intend on being a Java only solution. 



## Reference implementation

The reference implementation for QBit JSON WebSocket protocol is 
`io.advantageous.qbit.spi.BoonProtocolEncoder` and 
`io.advantageous.qbit.spi.BoonProtocolParser`.

If this draft specification is vague, the reference implementation is the final word.


## Protocol

Position: 0 
Description: Protocol Version Marker
Required Value: 0x1c

This just marks the stream as a QJAC (QBit JSON ASCII Connection)

Position: 1 
Description: Protocol Message Type Marker
Supported values: 'a', 'g', 'r'

An 'a' means single method call
A 'g' means a group of messages (events, method calls, and responses)
An 'r' means a single response to a method call


```java


    public static final int PROTOCOL_MARKER_VERSION_POSITION = 0;
    public static final int MESSAGE_TYPE_POSITION = 1;


    public static final int PROTOCOL_VERSION_MARKER = 0x1c;
    
    public static final int PROTOCOL_VERSION_1_METHOD_CALL = 'a';
    public static final int PROTOCOL_VERSION_1_GROUP = 'g';
    public static final int PROTOCOL_VERSION_1_RESPONSE = 'r';
    
    
    public static final int PROTOCOL_SEPARATOR = 0x1d;


    public static final int MESSAGE_ID_POS = 1;
    public static final int ADDRESS_POS = 2;
    public static final int RETURN_ADDRESS_POS = 3;
    public static final int HEADER_POS = 4;
    public static final int PARAMS_POS = 5;
    public static final int OBJECT_NAME_POS = 6;
    public static final int METHOD_NAME_POS = 7;
    public static final int TIMESTAMP_POS = 8;
    public static final int ARGS_POS = 9;
```

In QBit there are three types of messages: events, method calls and responses.

To encode a group of messages we do this:

```java


    @Override
    public String encodeAsString(Collection<Message<Object>> messages) {
        CharBuf buf = bufRef.get();
        buf.recycle();

        buf.addChar(PROTOCOL_VERSION_MARKER);
        buf.addChar(PROTOCOL_VERSION_1_GROUP);
        int index = 0;

        for ( Message<Object> message : messages ) {

            boolean encodeAddress = index == 0;

            if ( message instanceof MethodCall ) {
                encodeAsString(buf, ( MethodCall<Object> ) message, encodeAddress);
            } else if ( message instanceof Response ) {
                encodeAsString(buf, ( Response<Object> ) message, encodeAddress);
            } else if ( message instanceof Event ) {
                              encodeAsString(buf, ( Event<Object> ) message, encodeAddress);
            }
            buf.addChar(PROTOCOL_MESSAGE_SEPARATOR);

            index++;
        }

        return buf.toString();

    }

```


Then to encode a method, we have:

```java

        buf.addChar(PROTOCOL_MARKER);
        buf.addChar(PROTOCOL_VERSION_1);
        buf.addChar(PROTOCOL_SEPARATOR);
        buf.add(methodCall.id());
        buf.addChar(PROTOCOL_SEPARATOR);
        buf.add(methodCall.address());
        buf.addChar(PROTOCOL_SEPARATOR);

        buf.add(methodCall.returnAddress());

        buf.addChar(PROTOCOL_SEPARATOR);
        encodeHeadersAndParams(buf, methodCall.headers());
        buf.addChar(PROTOCOL_SEPARATOR);
        encodeHeadersAndParams(buf, methodCall.params());
        buf.addChar(PROTOCOL_SEPARATOR);
        buf.add(methodCall.objectName());
        buf.addChar(PROTOCOL_SEPARATOR);
        buf.add(methodCall.name());
        buf.addChar(PROTOCOL_SEPARATOR);
        buf.add(methodCall.timestamp());
        buf.addChar(PROTOCOL_SEPARATOR);
        final Object body = methodCall.body();
        final JsonSerializer serializer = jsonSerializer.get();
        if ( body instanceof Iterable ) {
            Iterable iter = ( Iterable ) body;
            for ( Object bodyPart : iter ) {

                serializer.serialize(buf, bodyPart);
                buf.addChar(PROTOCOL_ARG_SEPARATOR);
            }
        } else if ( body instanceof Object[] ) {
            Object[] args = ( Object[] ) body;

            for ( int index = 0; index < args.length; index++ ) {
                Object bodyPart = args[ index ];
                serializer.serialize(buf, bodyPart);
                buf.addChar(PROTOCOL_ARG_SEPARATOR);
            }
        } else if ( body != null ) {
            serializer.serialize(buf, body);
        }
    }

```





