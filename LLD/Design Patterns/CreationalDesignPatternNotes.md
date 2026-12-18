# Creational Design Patterns --- Quick Review Notes

Creational design patterns deal with **how objects are created**. They help keep object creation flexible and separate it from the code that uses the objects.

The five Gang of Four (GoF) creational patterns are:

1. Singleton
2. Factory Method
3. Abstract Factory
4. Builder
5. Prototype

---

## 1. Singleton

### Core idea

Ensure a class has a single shared instance within a defined scope, and provide a way to access it.

### Kid-friendly analogy

A school has one principal. Many students can visit the same principal; the school does not appoint a new principal for every student.

### Problem it solves

If many parts of an application need the same shared resource manager, creating a separate instance for each part may waste resources or cause inconsistent state.

### Common uses

- Application configuration
- A shared logger
- A database connection-pool manager (one pool per process, when appropriate)
- In-memory caches

### JavaScript example

```js
class Logger {
  static instance;

  constructor() {
    if (Logger.instance) {
      return Logger.instance;
    }

    this.createdAt = new Date();
    Logger.instance = this;
  }

  log(message) {
    console.log(`[LOG] ${message}`);
  }
}

const logger1 = new Logger();
const logger2 = new Logger();

console.log(logger1 === logger2); // true
```

### Remember

- Singleton controls **how many instances** are created.
- In Node.js, a singleton is generally limited to a module instance/process. Separate worker processes or server machines can each have their own instance.
- Do not use it automatically for every shared dependency. Dependency injection is often easier to test.

---

## 2. Factory Method

### Core idea

Define a creation method in a common creator abstraction, and let specialized creator classes decide which concrete product to instantiate.

### Kid-friendly analogy

A pizza shop has different pizza-making stations. The customer orders a type of pizza; the relevant station knows how to make it.

### Problem it solves

Client code should not need to know the details of constructing each concrete product. Different creators can provide different products behind a common interface.

### Common uses

- Notification providers (email, SMS, push)
- File exporters (PDF, CSV)
- Payment-provider integrations
- Different document parsers

### JavaScript example

```js
class Notification {
  send(message) {
    throw new Error("send() must be implemented");
  }
}

class EmailNotification extends Notification {
  send(message) {
    console.log("Email:", message);
  }
}

class SMSNotification extends Notification {
  send(message) {
    console.log("SMS:", message);
  }
}

class NotificationCreator {
  createNotification() {
    throw new Error("createNotification() must be implemented");
  }

  notify(message) {
    const notification = this.createNotification();
    notification.send(message);
  }
}

class EmailCreator extends NotificationCreator {
  createNotification() {
    return new EmailNotification();
  }
}

class SMSCreator extends NotificationCreator {
  createNotification() {
    return new SMSNotification();
  }
}

new EmailCreator().notify("Hello!");
new SMSCreator().notify("Your code is 1234");
```

### Remember

- The **creator's factory method** is overridden by specialized creators.
- The client uses the product through a common interface.
- The key idea is separating product creation from product use.
- A simple `if/else` function that returns different classes is often called a **Simple Factory**. It is useful, but is not by itself the classic GoF Factory Method pattern.

---

## 3. Abstract Factory

### Core idea

Provide an interface for creating **families of related products**without specifying their concrete classes.

### Kid-friendly analogy

A toy brand makes matching toy cars and toy bikes. Choose Brand A's factory and you get Brand A products; choose Brand B's factory and you get Brand B products.

### Problem it solves

An application needs groups of related objects that should work together. Abstract Factory keeps the family consistent and lets the application switch families without depending on their concrete classes.

### Common uses

- UI component families for different platforms or themes
- Cloud-provider-specific service families
- Provider-specific sets of API clients
- Database-specific related components

### JavaScript example

```js
class BrandACar {
  drive() {
    console.log("Driving Brand A car");
  }
}

class BrandABike {
  ride() {
    console.log("Riding Brand A bike");
  }
}

class BrandBCar {
  drive() {
    console.log("Driving Brand B car");
  }
}

class BrandBBike {
  ride() {
    console.log("Riding Brand B bike");
  }
}

class ToyFactory {
  createCar() {
    throw new Error("createCar() must be implemented");
  }

  createBike() {
    throw new Error("createBike() must be implemented");
  }
}

class BrandAFactory extends ToyFactory {
  createCar() { return new BrandACar(); }
  createBike() { return new BrandABike(); }
}

class BrandBFactory extends ToyFactory {
  createCar() { return new BrandBCar(); }
  createBike() { return new BrandBBike(); }
}

function useToys(factory) {
  const car = factory.createCar();
  const bike = factory.createBike();

  car.drive();
  bike.ride();
}

useToys(new BrandAFactory());
useToys(new BrandBFactory());
```

### Remember

- Abstract Factory creates a **family** of related products.
- Each concrete factory creates products that belong together.
- It is useful when consistency between related products matters.
- It can be overkill if there is only one product or no meaningful product family.

---

## 4. Builder

### Core idea

Construct a complex object step by step. The same construction process can create different configurations.

### Kid-friendly analogy

Build a LEGO house one piece at a time: walls, doors, windows, then roof. Another house can have a different set of options.

### Problem it solves

Constructors with many parameters become difficult to read and easy to misuse, especially when many parameters are optional.

### Common uses

- Complex request/configuration objects
- Query builders
- Email or report construction
- Booking requests with optional selections
- Test-data setup

### JavaScript example

```js
class User {
  constructor(name, email) {
    this.name = name;
    this.email = email;
  }
}

class UserBuilder {
  constructor(name, email) {
    this.user = new User(name, email);
  }

  setAge(age) {
    this.user.age = age;
    return this; // enables method chaining
  }

  setAddress(address) {
    this.user.address = address;
    return this;
  }

  setPhone(phone) {
    this.user.phone = phone;
    return this;
  }

  build() {
    return this.user;
  }
}

const user = new UserBuilder("Rahul", "rahul@example.com")
  .setAge(25)
  .setAddress("Delhi")
  .build();

console.log(user);
```

### Remember

- `return this` enables **method chaining**.
- `build()` returns the completed object.
- Builder is useful when construction has multiple steps or many optional choices.
- For simple objects, an object literal or ordinary constructor is usually clearer.
- A production builder may validate required fields and return a fresh, immutable result rather than exposing its internal object.

---

## 5. Prototype

### Core idea

Create a new object by copying an existing, configured object (the prototype).

### Kid-friendly analogy

You draw one dinosaur and use a photocopier to make copies instead of drawing it from scratch every time.

### Problem it solves

Sometimes an existing object is already configured and creating a similar object from scratch is repetitive or complicated. Cloning provides a starting point.

### Common uses

- Copying configured templates
- Creating variations of game entities
- Duplicating workflow or document templates
- Creating preconfigured test objects

### JavaScript example

```js
const original = {
  name: "Warrior",
  health: 100,
  equipment: {
    weapon: "Sword"
  }
};

// Deep clone for supported values
const copy = structuredClone(original);

copy.name = "Super Warrior";
copy.equipment.weapon = "Axe";

console.log(original.equipment.weapon); // "Sword"
console.log(copy.equipment.weapon);     // "Axe"
```

### Shallow copy vs deep copy

```js
const original = {
  name: "Dino",
  weapons: ["Fire", "Claws"]
};

const shallowCopy = { ...original };
shallowCopy.weapons.push("Laser");

console.log(original.weapons);
// ["Fire", "Claws", "Laser"] — nested array is shared
```

- **Shallow copy:** copies top-level properties; nested objects/arrays remain shared references.
- **Deep copy:** recursively copies supported nested data so changes to the copy do not affect the original.
- `structuredClone()` supports many built-in data types, but not functions or every custom object. It does not preserve custom class prototypes.
- JavaScript's `Object.create(proto)` is a different operation: it creates an object whose prototype is `proto`; it does not make an independent deep copy.

### Remember

Prototype is about **copying an existing object**, not building one step by step.

---

## Quick comparison

---

Pattern Main question it Easy example answers

---

Singleton How can everyone share Shared logger one instance?

Factory Method Which concrete product Email notification should this creator creator make?

Abstract Factory Which family of related Matching car and bike products should be from one brand created?

Builder How can I construct Configurable this complex object user/request step by step?

## Prototype How can I make a copy Clone a game character of this configured\
object?

### One-line memory trick

- **Singleton:** One shared instance.
- **Factory Method:** Delegate creation of a product.
- **Abstract Factory:** Create a family of related products.
- **Builder:** Build step by step.
- **Prototype:** Copy an existing object.

---

## Quick self-check

1. You need one shared logger instance in a Node.js process. Which pattern might help? **Singleton**
2. Different creators should decide which notification class to instantiate. Which pattern? **Factory Method**
3. You need matching platform-specific buttons and checkboxes. Which pattern? **Abstract Factory**
4. A request object has many optional settings. Which pattern? **Builder**
5. You have a configured template object and want a copy. Which pattern? **Prototype**