##Content
[Maven Dependency](#maven-dependency)

[Brief Introduction to the SBE Codec Structure] (#introduction)

The illustration of the usage of the codec is based upon the sample SBE XML template. There is a brief explanation on this sample XML. One needs to be familiar with the XML template before continuing. 

A sample java code is available here. 

<a name="maven-dependency"/> 
## Maven Dependency
To use the codec, the following dependency needs to be added to the pom file
```
  	<dependency>
	  <groupId>com.bunny.iris</groupId>
	  <artifactId>message</artifactId>
	  <version>1.0-SNAPSHOT</version>
   	</dependency>
```

<a name="introduction"/>
## Brief Introduction to the SBE Codec Structure

There are two main interfaces in the SBE codec. One is the [_Message_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/Message.html) which describes the SBE message structure. Another is the [_GroupObject_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/GroupObject.html) which allows the access to a section of a message to obtain or set values of fields. 

A helper class, [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/SBEMessageSchema.html), allows the creation of the [_Message_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/Message.html) from a SBE XML template or wrap(decode)/create(encode) a SBE message based upon a java byte array or a ByteBuffer.

The typical usage of the codec involves the following steps:

1. load SBE XML template and discover all message definitions using [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/SBEMessageSchema.html).

2. use a wrap call from [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/SBEMessageSchema.html) to wrap a java byte array or a ByteBuffer to obtain a [_GroupObject_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/GroupObject.html) to parse/modify an existing SBE meesage.

2. or use a create call from [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/SBEMessageSchema.html) to alternatively build a SBE message in a given java byte array or ByteBuffer. The create call returns a [_GroupObject_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/GroupObject.html) that is to set various fields in the message. 
