
Say you have 3 files: 

**`OrderService.java`**

```java
package in.coderarmy;

public class OrderService {

    EmailService notification = new EmailService();

    public void placeOrder() {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```

**`EmailService.java`**

```java
package in.coderarmy;

public class EmailService {

    public void sendNotification() {
        System.out.println("Email notification sent");
    }
}
```

**`Main.java`**

```java
package in.coderarmy;

public class Main {
    public static void main(String[] args) {
        OrderService order = new OrderService();
        order.placeOrder();
    }
}
```

We can say the `OrderService` depends on `EmailService`, since it has a method which requires this object to exist. 

However, creating a dependency for a concrete class (class which has all its methods defined) creates tight coupling. What if you needed to replace `EmailService` by `SmsService` or `PopUpNotificationservice`? You would need to edit the class and its functions, which goes against the SOLID principle.

This is basically hardcoding shit into your classes. Don't do this!

One thing we could do to fix this: Create a `NotificationService` Interface and let the classes `EmailService`, `PopUpNotificationservice`, `SmsService` implement it.

Does this really fix the problem though? Well, no. 

```java
public class OrderService {

    NotificationService notification = new EmailService();

    public void placeOrder() {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```

You still need to change `new EmailService()`, right? That means your `OrderService` has at least 2 reasons to change: change in functionality of `placeOrder()` and change in notification method. So, single responsibility principle is pretty much broken here!

The problem isn't dependency, it is creating the object for that dependency. Object creation shouldn't be a part of business logic. 

That's why you should use a damn constructor!

```java
public class OrderService {

    NotificationService notification;

    public OrderService(NotificationService notification) {
        this.notification = notification;
    }

    public void placeOrder() {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```
Now the good part is that the `Main` function only needs to change the implementation. The `Main` function hence, injects that dependency into `OrderService`. This is called Dependency Injection.

But there's another problem. The `Main` function could become quite complex. This is where Spring comes in.

In the above example, we are injecting dependency through a constructor. We can also do so using setters:

```java
public class OrderService {

    NotificationService notification;

    public OrderService(NotificationService notification) {
        this.notification = notification;
    }

    public void placeOrder() {
        System.out.println("Order placed");
        // actual business logic..
        notification.sendNotification();
    }

    public void setNotification(NotificationService notification) {
        this.notification = notification;
    }
}
```

In main, 

```java
public class Main {
    public static void main(String[] args) {
        NotificationService notification = new EmailService();
        //OrderService order = new OrderService(notification);
        OrderService order = new OrderService();
        order.setNotification(notification);
        order.placeOrder();
    }
}
```

There is also field injection, but it is possible when the instance variable is not private (which is rare and not recommended).


## IOC (Inversion of Control)

![](../assets/Pasted%20image%2020261225124515.png)

In this design, OrderService had control which service to use. The control is internal to OrderService.



![](../assets/Pasted%20image%2020261225124606.png)
![](../assets/Pasted%20image%2020261225124624.png)


In this design, Main has control which service to use. The control is external to OrderService.

The control is hence flipped!


![](../assets/Pasted%20image%2020261225124914.png)

Spring framework has a IOC container:

![](../assets/Pasted%20image%2020261225125042.png)


Also, objects managed by this IOC container are called Beans.

So, after we use Spring:

```mermaid
flowchart TB
    IoC1[IoC Container] -- "creates" --> Email[EmailService]
    IoC2[IoC Container] -- "creates" --> Order1[Order Service]
    IoC3[IoC Container] -- "Provides EmailService" --> Order2[Order Service]

```

IOC container performs the job of Main.