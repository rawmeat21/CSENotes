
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


## Working of IOC

Our IOC container roughly looks like this:

```mermaid
flowchart BT
    subgraph IoC["IOC Container"]
        Order[Order Service]
        Email[Email Service]
        Order --> Email
    end

```

The IOC container creates and manages both the `EmailService` and `OrderService` objects (beans) and injects `EmailService` into `OrderService` to satisfy its dependency.

There are 2 ways Spring can handle beans:

1. Annotation based
2. XML configuration based (older)

---
#### Brief detour - Java Reflections API

The **Java Reflection API** lets a program inspect and manipulate classes, interfaces, fields, constructors, and methods **at runtime**, even without knowing their names at compile time.

The entry point to everything in reflection is the **`java.lang.Class<T>`** object. IT IS AN OBJECT. Whenever the JVM loads a class into memory, it creates a single `Class` instance representing that **type's metadata** (its name, annotations, fields, constructors, methods, superclass, and interfaces). So, `Class` objects hold another class' metadata!


```java
// get class from the class full name
Class<?> clazz = Class.forName("in.coderarmy.OrderService");

// Inspect metadata
clazz.getDeclaredFields();       // All fields (including private)
clazz.getDeclaredMethods();      // All methods
clazz.getDeclaredConstructors(); // All constructors
clazz.getAnnotations();          // Runtime annotations like @Service, @Component
```

```java
Student s1 = new Student();
Class<Student> c1 = Student.class; // c1 contains metadata about Student class!
```
---

### Constructor injection (+ important annotations)

To allow IOC Container to manage an object, simply add `@Component` before the class definition:

`OrderService.java`:
```java
package com.example.demo;
import org.springframework.stereotype.Component;

@Component
public class OrderService {
    EmailService notification;
    @Autowired
    OrderService(EmailService notification)
    {
        this.notification = notification;
    }

    public void placeOrder()
    {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```

What is the use of `@Autowired`? - Well, the constructor needs an `EmailService` object. `Autowired` is a way to tell the IOC container to pass the `EmailService` bean to this constructor. The IOC container would have already created this object.

`EmailService.java`:
```java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class EmailService {
    public void sendNotification()
    {
        System.out.println("Notification sent");
    }
}
```
(For a second, assume that `EmailService` is currently not implementing any other class)


Also, in main we actually need to start the IOC container. In Spring, IOC container is basically `ApplicationContext`:

```java
package com.example.demo;

import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class DemoApplication {
	public static void main(String[] args) {
		ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
	}
}
```

`ApplicationContext` is an interface, So we need to pass an implementation. Since we're using annotation based IOC, use `AnnotationConfigApplicationContext`.

But, we're not done. we must also create a `@Configuration` class. This is require to actually manage the beans in the IOC container. In the above code, you can see that we're passing a `AppConfig.class` to `AnnotationConfigApplicationContext`. Here how this class looks like:


`AppConfig.java`:
```java
package com.example.demo;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("com.example.demo")
public class AppConfig {
    
}
```


`@ComponentScan` specifies which package to search for to locate the objects with `@Component`. It will perform a kind of DFS in `com/example/demo`, ie, it will also search for packages inside of it. You can also omit the `("com.example.demo")`, in that case `AppConfig` will search in the package where it is present (which in this case, is also `com.example.demo`).

Now, after the IOC container is created, you can basically think that your Beans are created inside the IOC container. You can get them using `getBean()`:

```java
public class DemoApplication {

	public static void main(String[] args) {
		ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
		
		OrderService os = context.getBean(OrderService.class);
		os.placeOrder();
	}
}
```

This is the most recommended approach so you should use this most of the time. In fact, if you have a single constructor, you don't even need `@Autowired`:

```java
@Component
public class OrderService {
    EmailService notification;
    
    OrderService(EmailService notification)
    {
        this.notification = notification;
    }

    public void placeOrder()
    {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```

Why constructor injection though?

- Dependency is wired at the time of object creation
- final variables can be used (We can have a `final` field and initialize it inside the constructor). Other injection methods (field and setter) won't allow this as final variables cannot be set once the object has been created.
- The class becomes easy to test.

### Setter injection

`OrderService.java`:
```java
package com.example.demo;
import org.springframework.stereotype.Component;

@Component
public class OrderService {
    EmailService notification;
    
    @Autowired
    public void setNotification(EmailService e)
    {
		this.notification = e;    
    }
    
    public void placeOrder()
    {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```

`DemoApplication.java`:
```java
public class DemoApplication {

	public static void main(String[] args) {
		ApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
		
		OrderService os = context.getBean(OrderService.class);
		os.placeOrder();
	}
}
```

How does this work? why does `os.placeOrder()` not give an error, since `notification` is `null`? 

- Spring scans the class for `@Autowired` annotations, finds `setNotification(EmailService e)`, and looks inside its container for an `EmailService` bean.
- Spring calls `os.setNotification(emailServiceBean)` on your behalf _before_ handing the `OrderService` bean over to `context.getBean(OrderService.class)`.


### Field injection

Finally, we can even do this:

```java
package com.example.demo;
import org.springframework.stereotype.Component;

@Component
public class OrderService {

	@Autowired
    EmailService notification;
    
    public void placeOrder()
    {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```

This is actually not recommended. 


## More about ApplicationContext

The flow is given like this:

1. Spring starts the IOC container (ApplicationContext)
2. Spring reads `AppConfig.java`
3. Spring processes `@ComponentScan`
4. Spring finds the `@Component` classes
5. Spring creates Bean definitions. This stores the definition / metadata of the classes. Example:

```mermaid
	classDiagram
    class EmailService {
        Bean name : emailService
        Bean class : in.coderarmy.EmailService
        Scope : singleton
        Dependency : no
    }
```

6. Spring now starts creating objects.

	Example: `EmailService e = new EmailService()`;

	Dependencies are created before the dependent objects. Now IOC looks like this:

```mermaid
flowchart BT
    subgraph IoC["IOC Container"]
        Order[Order Service]
        Email[Email Service]
        Order --> Email
    end

```

7. Application can now use the beans.


## Interfaces and IOC

Let's look at an earlier example:

```java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class OrderService {
    
    NotificationService notification;

    @Autowired
    public void OrderService(NotificationService e)
    {
		this.notification = e;    
    }

    public void placeOrder()
    {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```

```java
package com.example.demo;


public interface NotificationService {
    public void sendNotification();
}

```
```java
package com.example.demo;

import org.springframework.stereotype.Component;

@Component
public class EmailService implements NotificationService {
    
    public void sendNotification()
    {
        System.out.println("Notification sent");
    }
}
```


`OrderService` has an interface object as a dependency. What happens if there are multiple such implementations to choose from (say `SmsService`)?

If only 1 implementation has `@Component`, then there's no problem, the IOC container has just 1 choice, so everything works. 

If >1 implementations exists, then you're cooked. Spring will throw an error.

There is a way to fix this, using `@Primary` and `@Qualifier`

`@Primary` means give this class priority when conflicted:

```java
@Component
@Primary
public class EmailService implements NotificationService {
    
    public void sendNotification()
    {
        System.out.println("Notification sent");
    }
}
```


```java
@Component
public class SmsService implements NotificationService {
    
    public void sendNotification()
    {
        System.out.println("SMS sent");
    }
}
```

`@Qualifier` allows you to specify what to use:

```java
@Component
@Qualifier
public class EmailService implements NotificationService {
    
    public void sendNotification()
    {
        System.out.println("Notification sent");
    }
}
```


```java
@Component
@Qualifier
public class SmsService implements NotificationService {
    
    public void sendNotification()
    {
        System.out.println("SMS sent");
    }
}
```

In OrderService:

```java
package com.example.demo;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

@Component
public class OrderService {
    
    NotificationService notification;

    @Autowired
    
    // pass in the name of the bean inside @Qualifier(...)
    // Name of the bean for a class is same as the class Name but in camelCase
    // Or you can also set the name of the bean inside the @Qualifier in EmailService or SmsService
    public void OrderService(@Qualifier("emailService") NotificationService e)
    {
		this.notification = e;    
    }

    public void placeOrder()
    {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```

## More about @Component

```java
@Component
public class User {
    private String name;
    private int age;

    public User(String name, int age) {
        this.name = name;
        this.age = age;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }
}
```

Does the above code give an error?

YES. Why? - How do you expect the IOC container to create this object? It doesn't have a `String` or `int` inside it. 

Also, suppose you are using some objects from an external package in your project. Can you add `@Component` to them? Not really, those files will be read-only. 

How to tackle this? We need to look into the `AppConfig` class:

```java
package com.example.demo;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("com.example.demo")
public class AppConfig {
    
}
```

To handle creation of `User`, create a method in AppConfig:

```java
package com.example.demo;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("com.example.demo")
public class AppConfig {
	
	@Bean
	public User createUser() {
		return new User("Mr Cat", 5);
	}
}
```

`@Bean` tells Spring framework to call the methods under `@Bean` when it reads the rules in `AppConfig`.

Now we can get the object using:

```java
User u = context.getBean(User.class);

System.out.println(u.getName()); // Mr Cat
```

To create library objects, add:

```java
@Bean
public LibraryObject createLibaryObj() {
	return new LibraryObject(...);
}
```


Actually, there are 2 ways to create Beans:

![](../assets/Pasted%20image%2020261226143218.png)

`@Bean` is method wide
`@Component` is class wide

Sometimes `@Component` cannot be used, then you can use `@Bean`.

You can even stop adding `@Component` everywhere in earlier examples and instead do this:

```java
@Bean
public EmailService createEmailService()
{
	return new EmailService();
}

@Bean
public OrderService createOrderService(NotificationService ns)
{
	return new OrderService(ns);
}
```


Full method:

```java
package com.example.demo;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("com.example.demo")
public class AppConfig {
	
	@Bean
	public User createUser() {
		return new User("Mr Cat", 5);
	}
	
	@Bean
	public LibraryObject createLibaryObj() {
		return new LibraryObject(...);
	}
	
	@Bean
	public EmailService createEmailService()
	{
		return new EmailService();
	}
	
	@Bean
	public OrderService createOrderService(NotificationService ns)
	{
		return new OrderService(ns);
	}
}
```

1. Spring creates `User`
2. Spring creates `LibraryObject`
3. Spring creates `EmailService`
4. Spring creates `OrderService`. It needs a `NotificationService` object. Luckily, `EmailService` exists in IOC. This object is passed to the constructor of `OrderedService`.

What if you used setter injection though? The code would look something like this:

```java
package com.example.demo;
import org.springframework.stereotype.Component;

@Component
public class OrderService {
    EmailService notification;
    
    // no @Autowired anymore, let's do it manually
    public void setNotification(EmailService e)
    {
		this.notification = e;    
    }
    
    public void placeOrder()
    {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```

```java
@Bean
public OrderService createOrderService() {
    EmailService payment = createEmailService();
    OrderService order = new OrderService();
    order.setPaymentService(payment);

    return order;
}
```

This is manual wiring. 

But, you could have `@Autowired` and do this:

```java
package com.example.demo;
import org.springframework.stereotype.Component;

@Component
public class OrderService {
    EmailService notification;
    
    @Autowired
    public void setNotification(EmailService e)
    {
		this.notification = e;    
    }
    
    public void placeOrder()
    {
        System.out.println("Order placed");
        notification.sendNotification();
    }
}
```

```java
@Bean
public OrderService createOrderService() {
    return new OrderService();
}
```

What is going on here? Well first Spring will run `createOrderService()`. While creating the object, it will see `@Autowired` being present, so it will simply pass the already created `EmailService` object into `setNotification()`.


Let's quickly talk about this:

```java
@Configuration
@ComponentScan("com.example.demo")
public class AppConfig {

	@Bean
	public SmsService creatSmsService()
	{
		return new SmsService();
	}
	
	@Bean
	public EmailService createEmailService()
	{
		return new EmailService();
	}
	
	@Bean
	public OrderService createOrderService(NotificationService ns)
	{
		return new OrderService(ns);
	}
}
```

Again, when trying to create `OrderService`, Spring runs into an error as there are 2 implementations of `NotificationService`. Resolve using `@Primary`:

```java
@Configuration
@ComponentScan("com.example.demo")
public class AppConfig {

	@Bean
	@Primary
	public SmsService creatSmsService()
	{
		return new SmsService();
	}
	
	@Bean
	public EmailService createEmailService()
	{
		return new EmailService();
	}
	
	@Bean
	public OrderService createOrderService(NotificationService ns)
	{
		return new OrderService(ns);
	}
}
```


Or `@Qualifier`:

```java
@Configuration
@ComponentScan("com.example.demo")
public class AppConfig {

	@Bean
	@Qualifier
	public SmsService creatSmsService()
	{
		return new SmsService();
	}
	
	@Bean
	@Qualifier
	public EmailService createEmailService()
	{
		return new EmailService();
	}
	
	@Bean
	public OrderService createOrderService(@Qualifier("createEmailService") NotificationService ns)
	{
		return new OrderService(ns);
	}
}
```

In this case, the name of bean = name of the methods. 



Also, also, also, what if you have set up `@Component` on an object AND have a `@Bean` method for it? - The `@Bean` method is given priority in this case. Only 1 object is created.

Whew. That was fucking long.


Sources: https://www.youtube.com/watch?v=Az9tIgCdaRU&list=PLEYgx5hMdopw&index=6, Gemini Helium




