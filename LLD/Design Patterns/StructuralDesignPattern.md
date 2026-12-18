# Structural Design Patterns — Quick Review Notes

A beginner-friendly guide to all 7 GoF Structural Design Patterns, with simple analogies, definitions, backend examples, JavaScript snippets, and interview reminders.

## What are Structural Design Patterns?

Structural patterns explain how classes and objects are combined to build larger, flexible structures.

Think of building with LEGO: individual pieces are useful, but the way you connect them determines what you can build.

The seven GoF Structural patterns are:

1. Adapter
2. Bridge
3. Composite
4. Decorator
5. Facade
6. Flyweight
7. Proxy

---

# 1. Adapter Pattern — The Translator

## Simple analogy

Imagine your phone charger has a plug that doesn't fit the electrical socket in another country. A travel adapter changes the connection so the charger and socket can work together.

## Definition

The Adapter Pattern allows two incompatible interfaces to work together by translating one interface into another that the client expects.

**Remember:** Adapter = translator.

## Backend example

Your application expects flight data in this format:

```javascript
{
    flightNumber: "AI202",
    price: 5500,
    departure: "DEL",
    arrival: "BOM"
}
```

But a third-party provider returns:

```javascript
{
    flight_no: "AI202",
    fare_amount: 5500,
    origin: "DEL",
    destination: "BOM"
}
```

An adapter converts the provider's response into your application's format.

```javascript
class TripjackAPI {
    async getFlights() {
        return [{
            flight_no: "AI202",
            fare_amount: 5500,
            origin: "DEL",
            destination: "BOM"
        }];
    }
}

class TripjackAdapter {
    constructor(api) {
        this.api = api;
    }

    async searchFlights() {
        const flights = await this.api.getFlights();

        return flights.map(flight => ({
            flightNumber: flight.flight_no,
            price: flight.fare_amount,
            departure: flight.origin,
            arrival: flight.destination
        }));
    }
}

const flightService = new TripjackAdapter(new TripjackAPI());
const flights = await flightService.searchFlights();
```

## When to use it

- Integrating third-party APIs with different response formats.
- Reusing legacy code with an interface your application doesn't expect.
- Connecting payment, notification, or travel providers behind a consistent interface.

## Interview reminder

- Adapter is often introduced when two existing components are incompatible.
- It changes the interface seen by the client; it does not primarily add features.
- A simple `if/else` factory is not automatically the GoF Adapter pattern.

---

# 2. Bridge Pattern — Separate Two Things That Vary

## Simple analogy

Think of a remote control and a TV. Different remotes can control different TVs. The remote's controls and the TV's internal technology can evolve separately, as long as they share a compatible connection.

## Definition

The Bridge Pattern separates an abstraction from its implementation so that both can vary independently.

**Remember:** Bridge = two dimensions kept separate, connected by a reference.

## Backend example

A notification system has two dimensions:

- Notification type: normal or urgent.
- Delivery provider: email or SMS.

Without Bridge, you might create a separate class for every combination: NormalEmail, NormalSMS, UrgentEmail, UrgentSMS.

Instead, keep notification behavior separate from the delivery provider.

```javascript
class EmailProvider {
    sendMessage(message) {
        console.log(`Sending email: ${message}`);
    }
}

class SMSProvider {
    sendMessage(message) {
        console.log(`Sending SMS: ${message}`);
    }
}

class Notification {
    constructor(provider) {
        this.provider = provider;
    }

    send(message) {
        this.provider.sendMessage(message);
    }
}

class UrgentNotification extends Notification {
    send(message) {
        this.provider.sendMessage(`[URGENT] ${message}`);
    }
}

const email = new Notification(new EmailProvider());
const urgentSms = new UrgentNotification(new SMSProvider());

email.send("Your booking is confirmed");
urgentSms.send("Your payment failed");
```

## When to use it

- There are two or more independent dimensions that need to vary.
- You want to avoid a large number of classes for every combination.
- You want to swap implementations without changing high-level logic.

## Interview reminder

- Abstraction: the high-level concept, such as `Notification`.
- Implementor: the lower-level provider, such as `EmailProvider`.
- The abstraction holds a reference to the implementor and delegates work to it.
- Adapter makes existing incompatible interfaces work together; Bridge is generally a design choice that separates dimensions from the start.

---

# 3. Composite Pattern — Treat One and Many Alike

## Simple analogy

Think about a box of toys. It can contain individual toys and smaller boxes. You can ask a toy for its size, and you can ask a box for the combined size of everything inside it.

## Definition

The Composite Pattern lets clients treat individual objects and groups of objects uniformly through a common interface.

**Remember:** Composite = part-whole tree structure.

## Backend example: File system

A file has a size. A folder contains files and other folders, and its size is the sum of its children.

```javascript
class FileSystemItem {
    getSize() {
        throw new Error("getSize() must be implemented");
    }
}

class File extends FileSystemItem {
    constructor(name, size) {
        super();
        this.name = name;
        this.size = size;
    }

    getSize() {
        return this.size;
    }
}

class Folder extends FileSystemItem {
    constructor(name) {
        super();
        this.name = name;
        this.items = [];
    }

    add(item) {
        this.items.push(item);
    }

    getSize() {
        return this.items.reduce(
            (total, item) => total + item.getSize(),
            0
        );
    }
}

const root = new Folder("root");
const projects = new Folder("projects");

projects.add(new File("app.js", 3));
projects.add(new File("server.js", 4));

root.add(new File("resume.pdf", 2));
root.add(projects);

console.log(root.getSize()); // 9
```

The `Folder` can contain either `File` objects or other `Folder` objects. It calls the same `getSize()` operation on every child.

## Key terms

- **Component:** The common interface, such as `FileSystemItem`.
- **Leaf:** An individual object that has no children, such as `File`.
- **Composite:** An object that contains children, such as `Folder`.

## When to use it

- Data naturally forms a tree or hierarchy.
- You need to perform the same operation on individual objects and groups.
- Examples: file systems, organization charts, nested menus, product bundles, UI trees.

## Interview reminder

Composite is about representing part-whole hierarchies. It is not mainly about adding behavior to one object.

---

# 4. Decorator Pattern — Add Features by Wrapping

## Simple analogy

Imagine ordering a pizza. Start with a plain pizza, then add cheese, olives, and mushrooms. Each topping adds something without changing the original pizza recipe.

## Definition

The Decorator Pattern attaches additional responsibilities to an object dynamically by wrapping it with another object that exposes a compatible interface.

**Remember:** Decorator = add features by wrapping.

## Backend example: Payment processing

Start with a basic payment service. Then wrap it with logging and email decorators.

```javascript
class Payment {
    pay(amount) {
        console.log(`Payment successful: ₹${amount}`);
    }
}

class LoggingDecorator {
    constructor(payment) {
        this.payment = payment;
    }

    pay(amount) {
        console.log("Logging payment...");
        this.payment.pay(amount);
    }
}

class EmailDecorator {
    constructor(payment) {
        this.payment = payment;
    }

    pay(amount) {
        this.payment.pay(amount);
        console.log("Sending confirmation email...");
    }
}

const payment = new Payment();
const loggedPayment = new LoggingDecorator(payment);
const paymentWithEmail = new EmailDecorator(loggedPayment);

paymentWithEmail.pay(5000);
```

Output:

```text
Logging payment...
Payment successful: ₹5000
Sending confirmation email...
```

Each decorator wraps the previous object, adds its behavior, and delegates to it.

## When to use it

- Add optional features without modifying the original class.
- Combine behaviors dynamically.
- Avoid creating many subclasses for every feature combination.
- Examples: caching, logging, compression, encryption, retry behavior.

## Interview reminder

- Decorator and the wrapped object should expose a compatible interface.
- Decorators can be stacked.
- Decorator adds responsibilities; Adapter changes an interface; Proxy controls access.
- Express middleware can use a similar wrapping/delegation idea, but it is not automatically the classic GoF Decorator pattern.

---

# 5. Facade Pattern — One Simple Entry Point

## Simple analogy

You want a pizza at a restaurant. You tell the waiter what you want. The waiter coordinates the chef and kitchen staff. You don't need to manage every kitchen task yourself.

## Definition

The Facade Pattern provides a simple, unified interface to a complex subsystem.

**Remember:** Facade = one simple entry point for many complicated operations.

## Backend example: Flight booking

Booking a flight may require several services:

1. Check availability.
2. Process payment.
3. Create the booking.
4. Send confirmation.

The Facade coordinates them.

```javascript
class FlightService {
    async checkAvailability() {
        console.log("Checking availability...");
        return true;
    }
}

class PaymentService {
    async processPayment() {
        console.log("Processing payment...");
        return true;
    }
}

class BookingService {
    async createBooking() {
        console.log("Creating booking...");
        return { bookingId: "BK101" };
    }
}

class EmailService {
    async sendConfirmation(booking) {
        console.log(`Email sent for ${booking.bookingId}`);
    }
}

class FlightBookingFacade {
    constructor() {
        this.flight = new FlightService();
        this.payment = new PaymentService();
        this.booking = new BookingService();
        this.email = new EmailService();
    }

    async bookFlight() {
        if (!await this.flight.checkAvailability()) {
            throw new Error("Flight unavailable");
        }

        if (!await this.payment.processPayment()) {
            throw new Error("Payment failed");
        }

        const booking = await this.booking.createBooking();
        await this.email.sendConfirmation(booking);

        return booking;
    }
}

const facade = new FlightBookingFacade();
const booking = await facade.bookFlight();
```

The controller can call one method, `bookFlight()`, instead of coordinating every service itself.

## When to use it

- A subsystem has many services or complicated steps.
- Controllers or clients are tightly coupled to many internal components.
- You want a simple entry point for a common workflow.

## Interview reminder

- Facade does not remove or replace the underlying services.
- It coordinates them and hides unnecessary complexity from the client.
- It is not necessarily a security boundary or an authorization mechanism.

---

# 6. Flyweight Pattern — Share Common Data

## Simple analogy

Imagine a video game with thousands of trees. Many trees have the same type, colour, and texture, but each tree has a different position. Store the common tree information once and share it; keep each tree's position separately.

## Definition

The Flyweight Pattern reduces memory usage by sharing common, reusable state across many objects instead of storing duplicate copies.

**Remember:** Flyweight = share common data to save memory.

## Two important terms

- **Intrinsic state:** Shared information, such as tree type, colour, and texture.
- **Extrinsic state:** Unique information supplied from outside, such as each tree's position.

## Backend / application example

```javascript
class TreeType {
    constructor(name, color, texture) {
        this.name = name;
        this.color = color;
        this.texture = texture;
    }

    draw(x, y) {
        console.log(`Drawing ${this.name} at (${x}, ${y})`);
    }
}

class TreeFactory {
    constructor() {
        this.types = new Map();
    }

    getTreeType(name, color, texture) {
        const key = `${name}-${color}-${texture}`;

        if (!this.types.has(key)) {
            this.types.set(key, new TreeType(name, color, texture));
        }

        return this.types.get(key);
    }
}

class Tree {
    constructor(x, y, type) {
        this.x = x;
        this.y = y;
        this.type = type;
    }

    draw() {
        this.type.draw(this.x, this.y);
    }
}

const factory = new TreeFactory();
const oakType = factory.getTreeType("Oak", "Green", "Oak texture");

const trees = [
    new Tree(10, 20, oakType),
    new Tree(30, 40, oakType),
    new Tree(50, 60, oakType)
];

trees.forEach(tree => tree.draw());

console.log(trees[0].type === trees[1].type); // true
```

Three individual trees share one `TreeType` object.

## When to use it

- You have a very large number of similar objects.
- Many objects contain repeated, shareable data.
- Memory usage is a real concern.
- Examples: text glyphs, game objects, map markers, reusable configuration or metadata.

## Interview reminder

- Intrinsic = shared.
- Extrinsic = unique.
- Shared Flyweight state should generally be immutable or treated as read-only.
- Flyweight is not the same as Singleton: Flyweight can have many shared objects; Singleton controls one instance within a defined scope.

---

# 7. Proxy Pattern — The Security Guard

## Simple analogy

Imagine a security guard at a school entrance. Before allowing someone inside, the guard checks whether that person has permission. If allowed, the guard lets them through.

## Definition

The Proxy Pattern provides a substitute object that controls access to another object.

**Remember:** Proxy = a gatekeeper in front of the real object.

## Backend example: Protecting access to user data

```javascript
class UserService {
    getUser(userId) {
        console.log("Fetching user from database...");

        return {
            id: userId,
            name: "Aniket"
        };
    }
}

class UserServiceProxy {
    constructor(userService) {
        this.userService = userService;
    }

    getUser(requestingUserId, targetUserId) {
        if (requestingUserId !== targetUserId) {
            throw new Error("Access denied!");
        }

        return this.userService.getUser(targetUserId);
    }
}

const realService = new UserService();
const proxy = new UserServiceProxy(realService);

console.log(proxy.getUser(101, 101)); // Allowed
// proxy.getUser(101, 202);           // Throws "Access denied!"
```

The Proxy checks access before forwarding the request to the real service.

**Production note:** Authorization should be enforced on the server using trusted identity and permission data. Never trust a user ID supplied by the client as proof of identity.

## Common types of Proxy

| Type | Purpose | Example |
|---|---|---|
| Protection Proxy | Checks permission | Access control |
| Virtual Proxy | Delays expensive work | Lazy loading |
| Caching Proxy | Reuses previous results | API or database cache |
| Remote Proxy | Represents a remote object | Remote service client |

## When to use it

- Control access to an object.
- Add caching, logging, validation, or lazy loading around an object.
- Avoid repeatedly performing expensive operations.
- Examples: authorization layers, caching clients, remote service wrappers.

## Interview reminder

- Proxy controls access to the real object.
- Adapter changes an interface.
- Decorator adds responsibilities.
- A Proxy usually aims to preserve the interface expected by the client.

---

# Quick Comparison of All 7 Patterns

| Pattern | Main purpose | Easy way to remember |
|---|---|---|
| Adapter | Make incompatible interfaces work together | Translator |
| Bridge | Separate abstraction from implementation | Two independent sides connected |
| Composite | Treat individual objects and groups uniformly | Box of toys / folder tree |
| Decorator | Add responsibilities by wrapping | Pizza toppings |
| Facade | Simplify a complex subsystem | Restaurant waiter / one-button remote |
| Flyweight | Share common state to save memory | Shared tree type |
| Proxy | Control access to another object | Security guard |

## Common interview comparisons

### Adapter vs Bridge
- **Adapter:** Often used to make existing incompatible interfaces work together.
- **Bridge:** Separates abstraction and implementation so both can vary independently.

### Adapter vs Decorator vs Proxy
- **Adapter:** Changes the interface.
- **Decorator:** Adds behavior.
- **Proxy:** Controls access.

### Composite vs Decorator
- **Composite:** Builds a part-whole tree of objects.
- **Decorator:** Wraps an object to add behavior.

### Facade vs Proxy
- **Facade:** Simplifies access to a complex subsystem, often coordinating multiple components.
- **Proxy:** Stands in for a particular object and controls access to it.

### Flyweight vs Singleton
- **Flyweight:** Shares common state across many objects.
- **Singleton:** Controls creation so a class has one instance within its intended scope.

---

# Quick Self-Test

Try answering these without looking at the notes.

1. A third-party API returns different field names from what your application expects. Which pattern helps? **Adapter**
2. You want email and SMS notification implementations to vary independently from notification types. Which pattern helps? **Bridge**
3. A folder contains files and other folders, and you want to calculate total size uniformly. Which pattern helps? **Composite**
4. You want to add logging around an existing service without modifying it. Which pattern helps? **Decorator**
5. One method should coordinate availability, payment, booking, and email services. Which pattern helps? **Facade**
6. Thousands of objects share the same immutable configuration. Which pattern helps? **Flyweight**
7. You want to check access before a client reaches a real service. Which pattern helps? **Proxy**

---

## Memory Tricks

- **Adapter:** Translate.
- **Bridge:** Separate.
- **Composite:** Group.
- **Decorator:** Enhance.
- **Facade:** Simplify.
- **Flyweight:** Share.
- **Proxy:** Control.

## Final takeaway

Structural Design Patterns help you organize objects and classes so that your application is easier to extend, reuse, and maintain.

Don't memorize only the definitions. For each pattern, understand:

1. What problem does it solve?
2. What objects participate?
3. How do those objects communicate?
4. When would using the pattern be unnecessary?

That understanding is much more useful in real backend development and technical interviews.
