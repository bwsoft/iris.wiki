##Content

* [Maven Dependency](#maven-dependency)
* [Brief Introduction to the SBE Codec Structure] (#introduction)
* [Create a SBE XML Schema] (#schema)
* [Obtain GroupObject] (#groupobj)
* [Manipulating Fields via Group Object] (#fields)
    * [Set Values For Various Fields] (#setvalues)
        * [Set up a number field] (#setnumberfield)
        * [Set up an enum field] (#setenumfield)
        * [Set up an array field] (#setarrayfield)
        * [Set up a bit set field] (#setsetfield)
        * [Set up a composite field] (#setcompositefield)
        * [Set up a data, aka raw, field] (#setrawfield)
    * [Add/Delete a Row in a Repeating Group via GroupObjectArray] (#modifygroup)
    * [Get Values for Various Fields] (#getvalues)
        * [Get value from a number field] (#getnumberfield)
        * [Get value from an enum field] (#getenumfield)
        * [Get value from an array field] (#getarrayfield)
        * [Get value from a bitset field] (#getsetfield)
        * [Get value for a composite field] (#getcompositefield)
        * [Get value from a raw field] (#getrawfield)
        * [Get value from a constant field] (#getconstantfield)
    * [Get Values for a Field in a Group] (#getgroup)
* [Using Codec on One or Multiple Threads] (#thread)
* [Performance Consideration] (#performance)
    * [Avoid Search for Field Definition] (#avoidsearch)
    * [Avoid Creating Garbage in Using Byte Array] (#bytearray) 
* [Compare Different SBE Codecs] (#comparison)

The illustration of the usage of the codec is based upon [the sample SBE XML template](https://github.com/bwsoft/iris/blob/master/sample/src/main/resources/example-schema.xml). There is a brief [explanation](https://github.com/bwsoft/iris/wiki/Brief-Introduction-on-SBE) on this sample XML. One needs to be familiar with the XML template before continuing. 

A sample java code is available [here](https://github.com/bwsoft/iris/blob/master/sample/src/main/java/com/github/bwsoft/iris/sample/Car.java). It demonstrates on how to create SBE message schema and use it to encode/decode a SBE message.

<a name="maven-dependency"/> 
## Maven Dependency
To use the codec, the following dependency needs to be added to the pom file
```
	<dependency>
	  <groupId>com.github.bwsoft.iris</groupId>
	  <artifactId>message</artifactId>
	  <version>1.1.0</version>
	</dependency>
```

<a name="introduction"/>
## Brief Introduction to the SBE Codec Structure

The codec is structured to follow the SBE message structure. It contains a [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/SBEMessageSchema.html) that defines a set of related messages. The structure of each message within a schema is described by an interface, [_Message_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/Message.html). A [_GroupObject_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/GroupObject.html) is introduced to access a section of a message to obtain/set values of fields. The  [_GroupObject_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/GroupObject.html) is created from a [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/SBEMessageSchema.html) by wrapping an existing SBE message buffer or by creating an empty SBE message to a given java byte array or ByteBuffer.

The typical usage of the codec involves the following steps:

1. load SBE XML template and discover all message definitions using [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/SBEMessageSchema.html).

2. use a wrap call from [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/SBEMessageSchema.html) to wrap a java byte array or a ByteBuffer to obtain a [_GroupObject_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/GroupObject.html) to parse/modify an existing SBE meesage.

2. or use a create call from [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/SBEMessageSchema.html) to alternatively build a SBE message in a given java byte array or ByteBuffer. The create call returns a [_GroupObject_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/GroupObject.html) that is to set various fields in the message. 

<a name="schema"/>
## Create a SBE XML Template

The following piece of code loads all message definitions from the XML schema. In this particular example, the schema contains one message of Car with the message template ID of 1.

```
                // turn off the safe mode for better performance
		SBEMessageSchema.configSafeMode(false);

                // Typically the schema is created during the initialization with a _final_ modification. 
		SBEMessageSchema schema = null;
		try {
			schema = SBEMessageSchema.createSBESchema("src/main/resources/example-schema.xml");
		} catch (Exception e) {
			e.printStackTrace();
		} 
```

<a name="groupobj"/>
## Obtain GroupObject 

To create an empty message, use

```
                // buffer can be direct
		ByteBuffer buffer = ByteBuffer.allocateDirect(1028);

		// create the SBE message for Car. The template ID for Car is 1
		GroupObject msgObj = schema.createSbeBuffer(1, buffer, offset);
```

To wrap an existing message, use

```
		// wrap the SBE message
		GroupObject msgObj = schema.wrapSbeBuffer(buffer, offset);

                // print out the message type
		System.out.println("The message template Id: "+msgObj.getDefinition().getID());

```

At any moment, one can always obtain the JSON representation of the message definition and the message by using [MessageUtil](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/util/MessageUtil.html). But be aware of the performance impact of these calls. They cannot be invoked in the mission critical section. 

```
		System.out.println("The message definition is: "+MessageUtil.toJsonString(msgObj.getDefinition()));
		System.out.println("The message is: "+MessageUtil.toJsonString(msgObj));
```

<a name="fields"/>
## Manipulating Fields via GroupObject

The main methods in GroupObject are 

* setNumber/getNumber - to set or obtain a number to/from a number field
* setNumbers/getNumbers - to set or obtain a number array to/from a number field
* setBytes/getBytes - to set or obtain byte array to/from a field

There are other methods for better performance and convenient purpose. All setters and getters can be used simultaneously, that is, values can be retrieved while being set, or vice versa. It can be useful in a message gateway that is forwarding messages received to another network with some modifications. Refer to the [_GroupObject_](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/GroupObject.html) API reference for more details. 

<a name="setvalues"/>
#### Set Values For Various Fields

```
		// create the SBE message for Car
		GroupObject msgObj = schema.createSbeBuffer(1, buffer, offset);
		System.out.println("Empty message: "+MessageUtil.toJsonString(msgObj));
```
<a name="setnumberfield"/>
#### Set up a number field

```
/* Code continues from previous */		
		// Field: serialNumber - set up a number field of uint64
		msgObj.setNumber(msgObj.getField((short) 1), 1234567); 

		// Field: modelYear - set up a number field of unit16
		msgObj.setNumber(msgObj.getField((short) 2), 2016); 

		// Field: available - set up an enum of type uint8
		msgObj.setNumber(msgObj.getField((short) 3), BooleanType.TRUE.value()); 
```
<a name="setenumfield"/>
#### Set up an enum
```
/* Code continues from previous */		

		// Field: code - set up an enum of type char. Model is an Enum.
 		msgObj.setChar(msgObj.getField((short) 4),Model.C.value()); 
```
<a name="setarrayfield"/>
#### Set up an array field
```
/* Code continues from previous */		

		// Field: somenumber - set up a number array of type int[5]
		Integer[] someNumbers = {1,2,10,4,5};
		msgObj.setNumbers(msgObj.getField((short) 5), someNumbers, 0, 5); 

		// Field: vehicleCode - set up a char array of char[6].
		char[] vehicleCode = {'m','y','c','o','d','e'}; 
		msgObj.setChars(msgObj.getField((short) 6), vehicleCode, 0, 6); 
```
<a name="setsetfield"/>
#### Set up a bit set field
```
/* Code continues from previous */		
		
		// Field: extra - set up a bitset of uint8
		BitSet bitSet = new BitSet();
		bitSet.set(0);
		bitSet.set(2);
		byte value = bitSet.toByteArray()[0];
		msgObj.setByte(msgObj.getField((short) 7), value);
```
<a name="setcompositefield"/>
#### Set up a composite field
```
/* Code continues from previous */		
		
		// Field: engine - set up a composite field. Ignore all constant fields.
		Group engine = (Group) msgObj.getField((short) 8);
		msgObj.setNumber(engine.getField((short) 0), 1500); // Field: capacity - the first field in the composite field 
		msgObj.setNumber(engine.getField((short) 1), 6); // Field: numCylinders - the second field in the composite
		// Jump to the 3rd field to skip the constant field. 
		char[] manufactureCode = {'V','T','I'};
		msgObj.setChars(engine.getField((short) 3), manufactureCode, 0, 3); // Field: manufactureCode - the third field in the composite.
```
<a name="setrawfield"/>
#### Set up a data, aka raw, field
```
/* Code continues from previous */		

		// Field: model - set up a raw field. It is good to follow the order of a raw field. 
		// But not necessary.
		byte[] model = "Accord".getBytes();
		msgObj.setBytes(msgObj.getField((short) 18), model, 0, model.length);

		// Field: make - set up a raw field
		byte[] make = "Honda".getBytes();
		msgObj.setBytes(msgObj.getField((short) 17), make, 0, make.length);
		
		// Field: activationCode - set up a raw field
		byte[] activationCode = "deadbeef".getBytes();
		msgObj.setBytes(msgObj.getField((short) 19), activationCode, 0, activationCode.length);
```

<a name="modifygroup"/>
### Add/Delete a Row in a Repeating Group via GroupObjectArray

Any modification and/or access to a Group is via GroupObjectArray. One has to obtain the GroupObjectArray via getGroupArray call.
```
/* Code continues from previous */		

		// Field: fuelFigures - set up a group
		GroupObjectArray fuelFigures = msgObj.getGroupArray(msgObj.getField((short) 9));
		GroupObject fuelFigure = fuelFigures.addGroupObject(); // add a row to the group
		fuelFigure.setNumber(fuelFigure.getField((short) 10), 40); // Field: speed 
		fuelFigure.setNumber(fuelFigure.getField((short) 11), 25.5); // Field: mpg
		
		// Field: performanceFigures - set up a group
		GroupObjectArray performanceFigures = msgObj.getGroupArray(msgObj.getField((short) 12));
		GroupObject performanceFigure = performanceFigures.addGroupObject(); // add a row to the group
		performanceFigure.setNumber(performanceFigure.getField((short) 13), 89); // Field: octaneRating
		
		// Field: acclerations - set up a group within another group
		GroupObjectArray acclerations = performanceFigure.getGroupArray(performanceFigure.getField((short) 14));
		GroupObject accleration = acclerations.addGroupObject();
		accleration.setNumber(accleration.getField((short) 15), 60);
		accleration.setNumber(accleration.getField((short) 16), 2.5);
		
		// Field: fuelFigures - to add another row in the previous repeating group.
		// It is a good practice to add fields in sequence. But not necessary.
		fuelFigure = fuelFigures.addGroupObject(); // add a row to the group
		fuelFigure.setNumber(fuelFigure.getField((short) 10), 60); // Field: speed 
		fuelFigure.setNumber(fuelFigure.getField((short) 11), 30); // Field: mpg
```
A row in a GroupObjectArray can be deleted by
```
/* Code continues from previous */		

		fuelFigures.deleteGroupObject(0);
```

<a name="getvalues"/>
### Get Values for Various Fields

```
		// assume to read fields from an existing SBE message. It is also ok if the GroupObject is obtained by a creating call and the fields are being set before read.
		GroupObject msgObj = schema.wrapSbeBuffer(buffer, offset);
		System.out.println("The message template Id: "+msgObj.getDefinition().getID());
		System.out.println("The message is: "+MessageUtil.toJsonString(msgObj));
```
#### Get value from a number field <a name="getnumberfield"/>
```
/* Code continues from previous */		

		// Field: modelYear - get a number field of unit16
		System.out.println("Field: modelYear, Value: " + msgObj.getNumber(msgObj.getField((short) 2))); 
```
#### Get value from an enum field <a name="getenumfield"/>
```
/* Code continues from previous */		

		// Field: available - get an enum of type uint8
		// Option 1: to get its value
		Number availableValue = msgObj.getNumber(msgObj.getField((short) 3)); 
		// Option 2: to get its name, but slower in performance due to a Hashmap lookup.
		String availableEnumName = msgObj.getEnumName(msgObj.getField((short) 3)); 
		System.out.println("Field: available, Enum Value: "+availableValue.shortValue()+", Enum Name: "+availableEnumName);
```
#### Get value from an array field <a name="getarrayfield"/>
```
/* Code continues from previous */		

		// Field: someNumbers - get a number array
		Integer[] someNumbers = new Integer[5];
		msgObj.getNumbers(msgObj.getField((short) 5), someNumbers, 0, 5);
		System.out.print("Field: someNumbers, Value: ");
		for( int i = 0; i < someNumbers.length; i ++ ) {
			System.out.format("%d ", someNumbers[i]);
		}
		System.out.println();
```
#### Get value from a bitset field <a name="getsetfield"/>
```
/* Code continues from previous */		

		// Field: extra - get a bit choice field
		// Option 1: to get its value
		Number extraValue = msgObj.getNumber(msgObj.getField((short) 7));
		// Option 2: to get the bit set of all options (slower)
		boolean sunRoof = msgObj.isSet(msgObj.getField((short) 7), "sunRoof");
		boolean sportsPack = msgObj.isSet(msgObj.getField((short) 7), "sportsPack");
		boolean cruiseControl = msgObj.isSet(msgObj.getField((short) 7), "cruiseControl");
		System.out.println("Field: extra, Value: "+extraValue.intValue()+", sunRoof? "+sunRoof+", sportsPack? "+sportsPack+" ,cruiseControl? "+cruiseControl);
```
#### Get value for a composite field <a name="getcompositefield"/>
```
/* Code continues from previous */		

		// Field: engine - get a composite field
		Group engine = (Group) msgObj.getField((short) 8);
                // Field: capacity - the first field in the composite field 
		Number capacity = msgObj.getNumber(engine.getField((short) 0)); 
                // Field: numCylinders - the second field in the composite
		Number numCylinders = msgObj.getNumber(engine.getField((short) 1)); 
                // Field: maxRpm, a constant field.
		String maxRpm = msgObj.getString(engine.getField((short) 2));  
                // Field: manufactureCode - the third field in the composite.
		char[] manufactureCode = new char[128];
		msgObj.getChars(engine.getField((short) 3), manufactureCode, 0, 128); 
		String fuel = msgObj.getString(engine.getField((short) 4));
		System.out.println("Field: engine, Value: capacity="+capacity.shortValue()
		+", numCylinders="+numCylinders.shortValue()
		+", maxRpm="+maxRpm
		+",manufactureCode="+new String(manufactureCode).trim()
		+",fuel="+fuel);
```
#### Get value from a raw field <a name="getrawfield"/>
```
/* Code continues from previous */		

                // A larger array can be used to retrieve value from raw field or one can find out the size first
                int rawSize = msgObj.getSize(msgObj.getField((short) 18));

		// Field: model - get a raw field
		byte[] model = new byte[10];
		msgObj.getBytes(msgObj.getField((short) 18), model, 0, model.length);
		System.out.println("Field: model, Value: "+new String(model));
```
#### Get value from a constant field <a name="getconstantfield"/>
For a constant field, always use the getString(Field) method of the GroupObject.

<a name="getgroup"/>
### Get Values for a Field in a Group
For a group, one has to obtain its GroupObjectArray by calling getGroupArray(Field). After that a GroupObject can be obtained.
```
/* Code continues from previous */		

		// Field: performanceFigures - get a repeating group
		GroupObjectArray performanceFigures = msgObj.getGroupArray(msgObj.getField((short) 12));
                // get the first row
		GroupObject performanceFigure = performanceFigures.getGroupObject(0); 
                // get fields in the first row
		Number octaneRating = performanceFigure.getNumber(performanceFigure.getField((short) 13));
		System.out.println("Field: performanceFigures[0].octaneRating, Value: "+octaneRating.intValue());

		// Field: acclerations - a nested repeating group
		GroupObjectArray acclerations = performanceFigure.getGroupArray(performanceFigure.getField((short) 14));
                // get first row in acceleration
		GroupObject accleration = acclerations.getGroupObject(0);
                // get fields from the first row in the acceleration
		Number mph = accleration.getNumber(accleration.getField((short) 15));
		Number seconds = accleration.getNumber(accleration.getField((short) 16));
		System.out.println("Field: performanceFigures[0].accleration[0], Value: mph="+mph.intValue()+", seconds="+seconds.floatValue());
```

## Using Codec on One or Multiple Threads <a name="thread"/>

The codec is designed to be garbage-less. Resources are thread local and re-used for every wrap or create call. A thread needs to complete the process of a message before it handles another one by a new wrap or create call. In a rare case, when a thread has to inter-process multiple messages at the same time, multiple SBEMessageSchema instances have to be created. Some memories can be wasted when doing this since each schema will have a duplicate copy of the same message definitions. Hence it can be better to avoid this usage.

Different threads can share the same SBEMessageSchema instance and process messages concurrently. This can be needed in a use case when a gateway is handling messages received from different networks.

## Performance Consideration <a name="performance"/>
### Avoid Search for Field Definition <a name="avoidsearch"/>

The codec uses the offset value stored in the Field definition to retrieve/set a value in a field. This offset value is set during the initial creation of the Field definition for fixed size fields, or it is set during the wrap or create call for groups and raw fields. Hence it is very fast in retrieving or setting values. 

However it is a HashMap lookup in obtaining the Field definition using either _getField(int id)_ or _getField(String name)_. It is a performance concern if this lookup is done millions of times during the day. It is recommended to cache the definition of fields if they are being used repeatedly. And one also can consider group the related fields together in a logic unit for better OO programming. See coding example [here] (https://github.com/bwsoft/iris/blob/master/sample/src/main/java/com/github/bwsoft/iris/sample/FuelFigures.java).

### Avoid Creating Garbage in Using Byte Array <a name="bytearray"/>

The codec does not provide a direct support on byte array. It leaves this as a choice for a user. Hence it needs to be careful on how to use the byte array while meeting the expectation of this codec. It is a recommendation always to obtain the byte array from a ByteBuffer to avoid an additional wrap on byte array which can create garbage. See below as an example

```
   ByteBuffer byteBuffer = ByteBuffer.allocate(1024);
   byte[] byteArray = byteBuffer.array();
   // do something to populate array such as receiving a SBE message from a network connection which is byte array based.
   ......
   // parse the ByteBuffer that contains the SBE message
   GroupObject obj = schema.wrapSbeBuffer(byteBuffer, offset);
```

It needs to be aware that the codec does not manipulate the limit of the ByteBuffer. The limit can be set to the value of the buffer capacity when parsing or creating a SBE message. But the limit needs to be re-adjusted for other routines that depend upon a right limit value. See API doc on [message](http://bwsoft.github.io/iris/doc/com/github/bwsoft/iris/message/Message.html) for detail.  

## Compare Different SBE Codecs <a name="comparison"/>

There is also a good SBE codec provided by [RL-Logic] (https://github.com/real-logic). It is a message specific codec. A tool is used to generate a message specific encoder and decoder for every message in a SBE XML template. It posts a high performance both in encoding and decoding. However because of this nature, one has to be familiar with the naming convention for every message in order to use it. Specific code has to be written for different messages. No common type for the parsed results. In addition, because of its simplicity, there are also some special requirements that require a sequential handling on setting or getting values on/from certain fields. 

It can be an issue in maintaining the generated code, especially during the update of a SBE XML template. Generated code has to be versioned and saved. Application developers have to be aware of the difference among different versions and their compatibility and carefully match the version between the upstream and downstream applications. It can be erroneous.

To use an updated version of the generated code, it usually requires some change in the code such as a package name change on the generated code even though no other change is needed. It can also require a recompile and a redeployment. It can be an issue for operating a large distributed system.

In addition, because of the lack of a common structure, one has to typically create one especially on the decoding side for handling multiple messages at the same time. Especially this can be a case for a message gateway that handles messages from different networks at the same time. It can be a costly development and maintenance effort. 

The SBE codec in the current repository is attempting to address these challenges. It provides a common object, the _GroupObject_, that is common in accessing all fields in the message. It can be very convenient in handling different messages in the same way especially in a message gateway. No learning curve in handling different/updated messages. No generated code for different messages or message schemas. The only need is to provide a correct SBE XML template that is accessible via the classpath or file system by the codec. It can lower the development and maintenance cost. 

This codec provides a decoder that is compatible in performance with RL Logic decoder. However on the encoding side, RL Logic encoder can be much faster, in the scale of nano seconds, because this encoder needs to do a byte shift using array copy when the content in a group or raw field is changed. But this encoder can be much faster than RL Logic encoder in modifying a message. It allows a change on individual fields without recomposing the entire message which RL Logic encoder cannot do.

In general, here are some recommendations for considerations. When producing a message on the producer side and when most field values need to be changed for each message, RL encoder may have an advantage. When producing a message and each message after that is an update to the previous message, the current encoder may be faster. On the consumption side, when handling a schema with many messages, especially when handling messages from multiple producers with different schemas and/or versions, the current decoder may have advantage over the RL Logic decoder. On the opposite side, when only consuming a couple of messages and when every field of a message needs to be processed, RL Logic decoder will allow a more message specific coding. 