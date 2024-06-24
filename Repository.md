The repositories are the main classes that are used to communicate with the database. The repositories are used to get, save, update and delete the entities. As mentioned above, JPA is used in this project. Thats the reason why all the repositories are implementing the `JpaRepository` interface.

```java
@Repository
public interface DeviceSpecsRepository extends JpaRepository<DeviceSpecs, Long> {

    /**
     * Method that retrieves all the DeviceSpecs from the database that belong to a certain device.
     *
     * @param device The device to which the specs belong
     * @return A list of all the DeviceSpecs that belong to the given device
     */
    List<DeviceSpecs> findByDevice(Device device);
}
```

As you can see, this class is very small. All the operations like save, update, delete, etc. are already implemented in the `JpaRepository` interface. You don't have to write these methods yourself. Additionally, you can easily add your own methods to the repository. The `findByDevice` method is a custom method that is used to get all the specs that belong to a certain device. This method is, for example, used in the `MainDeviceService.java` class. 

```java
// MainDeviceService.java

List<DeviceSpecs> deviceSpecs = this.deviceSpecsRepository.findByDevice(device);
```

Learn more about `JPA` [here](https://en.wikipedia.org/wiki/Java_Persistence_API).