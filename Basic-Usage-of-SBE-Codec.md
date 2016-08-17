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
    * [Get Values for a Field in a Group] (#getgroup)
* [Using Codec on One or Multiple Threads] (#thread)
* [Performance Consideration] (#performance)
* [Compare Different SBE Codec] (#comparison)

The illustration of the usage of the codec is based upon [the sample SBE XML template](https://github.com/bwsoft/iris/blob/master/sample/src/main/resources/example-schema.xml). There is a brief [explanation](https://github.com/bwsoft/iris/wiki/Brief-Introduction-on-SBE) on this sample XML. One needs to be familiar with the XML template before continuing. 

A sample java code is available [here](https://github.com/bwsoft/iris/blob/master/sample/src/main/java/com/bwsoft/iris/sample/Car.java). It demonstrates on how to create SBE message schema and use it to encode/decode a SBE message.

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

The codec is structured to follow the SBE message structure. It contains a [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/SBEMessageSchema.html) that defines a set of related messages. The structure of each message within a schema is described by an interface, [_Message_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/Message.html). A [_GroupObject_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/GroupObject.html) is introduced to access a section of a message to obtain/set values of fields. The  [_GroupObject_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/GroupObject.html) is created from a [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/SBEMessageSchema.html) by wrapping an existing SBE message buffer or by creating an empty SBE message to a given java byte array or ByteBuffer.

The typical usage of the codec involves the following steps:

1. load SBE XML template and discover all message definitions using [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/SBEMessageSchema.html).

2. use a wrap call from [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/SBEMessageSchema.html) to wrap a java byte array or a ByteBuffer to obtain a [_GroupObject_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/GroupObject.html) to parse/modify an existing SBE meesage.

2. or use a create call from [_SBEMessageSchema_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/SBEMessageSchema.html) to alternatively build a SBE message in a given java byte array or ByteBuffer. The create call returns a [_GroupObject_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/GroupObject.html) that is to set various fields in the message. 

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

At any moment, one can always obtain the JSON representation of the message definition and the message by using [MessageUtil](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/util/MessageUtil.html). But be aware of the performance impact of these calls. They cannot be invoked in the mission critical section. 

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

There are other methods for better performance and convenient purpose. Refer to the [_GroupObject_](http://bwsoft.github.io/iris/doc/com/bwsoft/iris/message/GroupObject.html) API reference for more details. 

<a name="setvalues"/>
### Set Values For Various Fields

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
### Set up an enum
```
/* Code continues from previous */		

		// Field: code - set up an enum of type char. Model is an Enum.
 		msgObj.setChar(msgObj.getField((short) 4),Model.C.value()); 
```
<a name="setarrayfield"/>
### Set up an array field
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
### Set up a bit set field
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
### Set up a composite field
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
### Set up a data, aka raw, field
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

<a name="getgroup"/>
### Get Values for a Field in a Group

## Using Codec on One or Multiple Threads <a name="thread"/>

### Performance Consideration <a name="performance"/>

### Compare Different SBE Codec <a name="comparison"/>

