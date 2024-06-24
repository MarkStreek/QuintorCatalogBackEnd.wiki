Right before starting the 'real' development of the project, it's necessary to create a database design. Below you can find the database schema. The fields of the tables are in Dutch, but if you closely look at the table names and structure, you can understand the schema. 


> See the README of the project for the picture


Just like you will expect, `Devices` contains all the devices. The `Locations` table contains all the locations. The `BorrowedStatus` table contains all the borrowed statuses. The `Users` table contains all the users. The `DeviceSpecs` table contains all the device specifications. 

The DeviceSpecs and Spec table need a closer look. The `DeviceSpecs` contains a `Device` id and a `Spec` id. The Spec id is placed in a different table. This is because it's now future and expanding proof. A user can add a new spec in the spec table and give it a value in the DeviceSpecs table. They are completely separate from each-other. In other words, you don't have to use empty fields in the DeviveSpecs if you have devices without that spec. You simply tell which spec you have and give it a value. You can reuse them as well. 

There is end-point in the application that is used to serve all the current specs in the database to the front end. The `getAllSpecs` method in the `SpecController.java` class makes sure of that.

```java
// SpecController.java

@GetMapping
public Map<String, String> getAllSpecs() {
    return specsService.getAllSpecs();
}
```