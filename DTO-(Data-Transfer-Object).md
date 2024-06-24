When listing devices in the frond end, you need devices, locations, device specification, etc. It is very redundant to first request the devices, then the locations, etc. Here comes the DTO package in play. DTO stands for Data Transfer Object. The DTO package contains objects that are used to transfer data from the back end to the front end. The `DeviceDTO.java` class is the most important class in the DTO package. This class contains all the information that is needed to display a device in the front end. Additionally, The `DeviceDTO.java` is also used as incoming request. 

A small part of the `DeviceDTO.java` class

```java
// DeviceDTO.java

@Setter
@Getter
public class DeviceDTO {

  private Long id;

  @NotNull
  @NotEmpty(message = "Type mag niet leeg zijn")
  @Length(min = 1, max = 50, message = "Type moet tussen de 1 en 50 karakters lang zijn")
  private String type;

  @NotNull
  @NotEmpty(message = "Merk mag niet leeg zijn")
  @Length(min = 1, max = 50, message = "Merk moet tussen de 1 en 50 karakters lang zijn")
  private String brandName;

  @NotNull
  @NotEmpty(message = "Model mag niet leeg zijn")
  @Length(min = 1, max = 50, message = "Model moet tussen de 1 en 50 karakters lang zijn")
  private String model;
```

As mentioned this object is also used for incoming request, so all the fields are annotated with `@NotNull`, `@NotEmpty`, `@Length`. The `@Valid` annotation is placed in the controller and is checking for more validation annotations (`@NotNull`, `@NotEmpty`, `@Length`, etc.) in the incoming request object.

More about validation in the [controllers section](#controllers). The `message()` field are for the exception handler. When an incoming object isn't valid, this message is passed to the exception handler. More about exception handler in the [exception handler section](#exception-handler--restcontrolleradvice).

Right before sending the data to the front end, the right database lines are called from the database and converted to DTO. This is done in the `Converter` classes. The `Converter.java` class contains a method that: creates a new DTO object, sets the right values with incoming database lines (devices, locations, specifications, etc.) and returns the DTO object. Below is an example of a converter method in `BorrowDTOConverter.java` class:

```java
// BorrowDTOConverter.java

@Override
public BorrowDTO apply(BorrowedStatus borrowedStatus) {
    BorrowDTO borrowDTO = new BorrowDTO();
    borrowDTO.setId(borrowedStatus.getId());
    // Create a new User and Device object
    User user = createUser(borrowedStatus);
    Device device = createDevice(borrowedStatus);
    Location location = createLocation(borrowedStatus);

    // Set the User and Device object to the BorrowDTO object
    borrowDTO.setUser(user);
    borrowDTO.setDevice(device);
    device.setLocation(location);

    log.info("Converted borrowed status: {}", borrowDTO);
    return borrowDTO;
}
```

The method creates a new BorrowDTO object, the values are set with the provided data from the database (borrowedStatus) and that's basically it. After converting, the DTO object is sent to the front end using the controller.

> Attention: if the DTO needs to be expanded in the future, make sure to both edit the DTO and the converter. The converter is easily forgotten, but is simple to edit.