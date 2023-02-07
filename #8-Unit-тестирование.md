```java
package com.example.testirovanie;

import javafx.application.Platform;
 import org.junit.jupiter.api.BeforeAll;

import static org.junit.Assert.*;

public class UserTesting {

@BeforeAll
static void initJfxRuntime() {
    Platform.startup(() -> {});
}

@org.junit.Test
public void getFirstName() {
    User user = new User("firstname","String lastName","zxc","123qweasd","String location","String gender");
    assertEquals("firstname", user.getFirstName());
}

@org.junit.Test
public void setFirstName() {
    User user = new User("firstname","String lastName","String userName","123qweasd","String location","String gender");
    assertEquals("firstname", user.getFirstName());
}

@org.junit.Test
public void setUserName() {
    User user = new User("firstname","String lastName","zxc","123qweasd","String location","String gender");
    assertEquals("zxc", user.getUserName());
}

@org.junit.Test
public void getPassword() {
    User user = new User("firstname","String lastName","zxc","123qweasd","String location","String gender");
    assertEquals("123qweasd",user.getPassword());
}
```
![image](https://user-images.githubusercontent.com/101409447/217301152-93b82ad4-9c2a-4126-9730-e436ecaf6ef3.png)
