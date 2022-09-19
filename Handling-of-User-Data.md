Discdoor stores user data in a MongoDB database.

We have chosen MongoDB because it is great for single, non relational documents like user records.

MongoDB documents also follow the BSON format, which integrates nicely with JSON. This integration is important because it makes deserialization very simple, since most JS runtimes include a JSON serializer/deserializer by default.