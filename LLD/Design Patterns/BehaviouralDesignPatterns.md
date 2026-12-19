# Behavioral Design Patterns — Quick Review Notes

A beginner-friendly revision guide to all **11 Gang of Four (GoF) Behavioral Design Patterns**, with simple analogies, JavaScript examples, backend use cases, and interview reminders.

> **Big idea:** Behavioral patterns focus on how objects communicate, share responsibilities, and coordinate their work.

## Contents

1. [Observer](#1-observer)
2. [Strategy](#2-strategy)
3. [Command](#3-command)
4. [Chain of Responsibility](#4-chain-of-responsibility)
5. [State](#5-state)
6. [Iterator](#6-iterator)
7. [Mediator](#7-mediator)
8. [Memento](#8-memento)
9. [Template Method](#9-template-method)
10. [Visitor](#10-visitor)
11. [Interpreter](#11-interpreter)
12. [Quick comparison](#12-quick-comparison)
13. [Interview revision checklist](#13-interview-revision-checklist)

---

## 1. Observer

### Simple analogy

Imagine subscribing to a YouTube channel. When the channel uploads a video, all subscribers receive a notification. The channel does not need to individually know what each subscriber will do with the notification.

### Definition

Observer defines a **one-to-many relationship**: when one object (the Subject) changes or publishes an event, its registered observers are notified.

### Main participants

- **Subject / Publisher:** Maintains a list of observers and notifies them.
- **Observer / Subscriber:** Receives the notification.
- **Concrete observers:** Perform their own actions when notified.

### JavaScript example

```javascript
class Order {
  constructor() {
    this.observers = [];
  }

  subscribe(observer) {
    this.observers.push(observer);
  }

  unsubscribe(observer) {
    this.observers = this.observers.filter(
      item => item !== observer
    );
  }

  notify(event) {
    for (const observer of this.observers) {
      observer.update(event);
    }
  }

  placeOrder(orderId) {
    console.log(`Order ${orderId} placed`);
    this.notify({ type: "ORDER_PLACED", orderId });
  }
}

const emailService = {
  update: event => console.log("Send confirmation email", event.orderId)
};

const inventoryService = {
  update: event => console.log("Update inventory", event.orderId)
};

const order = new Order();
order.subscribe(emailService);
order.subscribe(inventoryService);
order.placeOrder("ORD-101");
```

### Backend use cases

- Notify email/SMS services when an order is placed.
- Update search indexes when product data changes.
- Trigger analytics when a business event occurs.
- Notify connected clients about updates.

### When to use it

Use Observer when one event should notify multiple interested components, and the publisher should not need to know the details of each subscriber.

### Remember

**Observer = One publisher notifies many subscribers.**

> Kafka and RabbitMQ support distributed publish/subscribe messaging, which is related in spirit. They are messaging infrastructure, not the GoF Observer pattern itself.

---

## 2. Strategy

### Simple analogy

You need to get to school. You can travel by bus, car, or bicycle. The destination stays the same, but you choose a different way to get there.

### Definition

Strategy defines a family of interchangeable algorithms, puts each algorithm behind a common interface, and lets the caller choose which one to use.

### Main participants

- **Strategy:** Common method that each algorithm implements.
- **Concrete strategies:** Different implementations of the algorithm.
- **Context:** Uses the selected strategy.

### JavaScript example

```javascript
class StandardShipping {
  calculate() {
    return 50;
  }
}

class ExpressShipping {
  calculate() {
    return 150;
  }
}

class Shipping {
  constructor(strategy) {
    this.strategy = strategy;
  }

  setStrategy(strategy) {
    this.strategy = strategy;
  }

  calculateFee() {
    return this.strategy.calculate();
  }
}

const shipping = new Shipping(new StandardShipping());
console.log(shipping.calculateFee()); // 50

shipping.setStrategy(new ExpressShipping());
console.log(shipping.calculateFee()); // 150
```

### Backend use cases

- Different payment methods or payment-routing algorithms.
- Shipping fee calculation.
- Discount and pricing rules.
- Different authentication mechanisms.
- Choosing between external service providers.

### When to use it

Use Strategy when you have several ways to perform the same task and want to switch between them without filling the context with large `if/else` or `switch` statements.

### Remember

**Strategy = Choose how to perform a task.**

---

## 3. Command

### Simple analogy

A TV remote has buttons for power, volume, and mute. The remote triggers an action without needing to know the internal details of how the TV performs it.

### Definition

Command turns a request or action into an object. This separates the object that requests an action from the object that performs it.

### Main participants

- **Command:** Common operation, often named `execute()`.
- **Concrete command:** Stores the details of a particular action.
- **Receiver:** Performs the actual work.
- **Invoker:** Triggers the command.
- **Client:** Creates and connects the command, receiver, and invoker.

### JavaScript example

```javascript
class OrderService {
  createOrder(id) {
    console.log(`Order ${id} created`);
  }

  cancelOrder(id) {
    console.log(`Order ${id} cancelled`);
  }
}

class CreateOrderCommand {
  constructor(service, id) {
    this.service = service;
    this.id = id;
  }

  execute() {
    this.service.createOrder(this.id);
  }
}

class CommandInvoker {
  run(command) {
    command.execute();
  }
}

const service = new OrderService();
const invoker = new CommandInvoker();
const command = new CreateOrderCommand(service, "ORD-101");

invoker.run(command);
```

### Backend use cases

- Queueing work for background execution.
- Scheduling tasks.
- Retrying operations (with suitable idempotency and error handling).
- Keeping an audit trail of requested actions.
- Implementing undo/redo when an inverse operation is available.

### When to use it

Use Command when you want to represent, store, queue, log, schedule, or execute a request independently of the code that created it.

### Remember

**Command = Package an action so it can be executed.**

---

## 4. Chain of Responsibility

### Simple analogy

A customer complaint first goes to a support agent. If the agent cannot solve it, it moves to a manager, and then perhaps to a specialist.

### Definition

Chain of Responsibility passes a request through a sequence of handlers. Each handler can process the request, reject it, or pass it to the next handler.

### Main participants

- **Handler:** Defines the handling method and often a reference to the next handler.
- **Concrete handlers:** Perform individual checks or actions.
- **Client:** Starts the request at the first handler.

### JavaScript example

```javascript
class Handler {
  setNext(handler) {
    this.next = handler;
    return handler;
  }

  handle(request) {
    return this.next ? this.next.handle(request) : "Allowed";
  }
}

class ApiKeyHandler extends Handler {
  handle(request) {
    if (!request.apiKey) return "Missing API key";
    console.log("API key checked");
    return super.handle(request);
  }
}

class AuthenticationHandler extends Handler {
  handle(request) {
    if (!request.user) return "Not authenticated";
    console.log("User authenticated");
    return super.handle(request);
  }
}

class AdminHandler extends Handler {
  handle(request) {
    if (!request.user.isAdmin) return "Access denied";
    console.log("Permission checked");
    return super.handle(request);
  }
}

const apiKey = new ApiKeyHandler();
apiKey
  .setNext(new AuthenticationHandler())
  .setNext(new AdminHandler());

console.log(apiKey.handle({
  apiKey: "abc",
  user: { id: 1, isAdmin: true }
}));
```

### Backend use cases

- Request validation and authentication pipelines.
- Logging, rate limiting, and authorization middleware.
- Approval and escalation workflows.
- Processing events through a sequence of filters.

### When to use it

Use Chain of Responsibility when a request may need several independent handlers, and you want to change the order or composition of those handlers.

### Remember

**Chain = Pass the request along until it is handled or rejected.**

> Express middleware uses a similar chain-like idea (`next()`), although it is not automatically an exact implementation of the GoF pattern.

---

## 5. State

### Simple analogy

A traffic light behaves differently depending on whether it is red, yellow, or green. Its current state determines what it should do.

### Definition

State lets an object change its behavior when its internal state changes. State-specific behavior is moved into separate state objects.

### Main participants

- **Context:** The object whose behavior changes.
- **State:** Common interface for state-specific behavior.
- **Concrete states:** Implement behavior for a particular state and may trigger transitions.

### JavaScript example

```javascript
class PendingState {
  confirm(order) {
    console.log("Order confirmed");
    order.setState(new ConfirmedState());
  }

  ship() {
    console.log("Cannot ship a pending order");
  }
}

class ConfirmedState {
  ship(order) {
    console.log("Order shipped");
    order.setState(new ShippedState());
  }
}

class ShippedState {
  ship() {
    console.log("Order is already shipped");
  }
}

class Order {
  constructor() {
    this.state = new PendingState();
  }

  setState(state) {
    this.state = state;
  }

  confirm() {
    this.state.confirm(this);
  }

  ship() {
    this.state.ship(this);
  }
}

const order = new Order();
order.ship();    // Cannot ship a pending order
order.confirm(); // Order confirmed
order.ship();    // Order shipped
```

### Backend use cases

- Order lifecycle: Pending → Confirmed → Shipped → Delivered.
- Payment lifecycle: Initiated → Processing → Successful/Failed.
- Background jobs: Queued → Running → Completed/Failed.
- User account lifecycle: Active → Suspended → Deactivated.

### When to use it

Use State when an object's allowed actions and behavior depend heavily on its current state, especially when many conditional branches are becoming difficult to maintain.

### Remember

**State = Behavior depends on the object's current condition.**

---

## 6. Iterator

### Simple analogy

You have a box of chocolates and take them one at a time. You do not need to know how the chocolates are arranged inside the box.

### Definition

Iterator provides a standard way to traverse a collection one element at a time without exposing the collection's internal representation.

### Main participants

- **Iterator:** Provides access to the next element.
- **Concrete iterator:** Tracks the current position.
- **Aggregate / Collection:** Holds items and creates an iterator.

### JavaScript example

```javascript
class StudentCollection {
  constructor(students) {
    this.students = students;
  }

  [Symbol.iterator]() {
    let index = 0;
    const students = this.students;

    return {
      next() {
        if (index < students.length) {
          return { value: students[index++], done: false };
        }

        return { value: undefined, done: true };
      }
    };
  }
}

const students = new StudentCollection(["Rahul", "Amit", "Priya"]);

for (const student of students) {
  console.log(student);
}
```

### Backend use cases

- Traversing custom data structures.
- Processing records incrementally.
- Reading files or streams piece by piece.
- Working with paginated or batched data.

### When to use it

Use Iterator when callers need a consistent way to traverse a collection without depending on how that collection stores its elements.

### Remember

**Iterator = Give me the next item.**

> Database cursors, streams, and pagination can provide incremental access to data, though their implementation details are not necessarily the GoF Iterator pattern.

---

## 7. Mediator

### Simple analogy

At an airport, airplanes communicate with the air traffic controller rather than coordinating every interaction directly with every other airplane.

### Definition

Mediator introduces a central object that coordinates communication between a group of objects, reducing direct dependencies between them.

### Main participants

- **Mediator:** Coordinates interactions.
- **Concrete mediator:** Implements the coordination rules.
- **Colleagues:** Objects that communicate through the mediator.

### JavaScript example

```javascript
class ChatRoom {
  constructor() {
    this.users = [];
  }

  addUser(user) {
    this.users.push(user);
  }

  sendMessage(message, sender) {
    for (const user of this.users) {
      if (user !== sender) {
        user.receive(message, sender.name);
      }
    }
  }
}

class User {
  constructor(name, chatRoom) {
    this.name = name;
    this.chatRoom = chatRoom;
  }

  send(message) {
    this.chatRoom.sendMessage(message, this);
  }

  receive(message, sender) {
    console.log(`${this.name} received from ${sender}: ${message}`);
  }
}

const room = new ChatRoom();
const rahul = new User("Rahul", room);
const amit = new User("Amit", room);
const priya = new User("Priya", room);

room.addUser(rahul);
room.addUser(amit);
room.addUser(priya);

rahul.send("Hello everyone!");
```

### Backend use cases

- Coordinating interactions in a workflow.
- Chat-room message coordination.
- UI components communicating through a central coordinator.
- Orchestrating several services in a business process.

### When to use it

Use Mediator when many objects communicate with one another directly, creating a complicated web of dependencies. A mediator can centralize those interactions.

### Remember

**Mediator = One middleman coordinates everyone.**

> A service orchestrator can use the Mediator idea. However, not every microservice orchestrator is a GoF Mediator implementation.

---

## 8. Memento

### Simple analogy

A video game lets you save your progress. If something goes wrong, you can load a previous save and continue from that point.

### Definition

Memento captures an object's state so it can be restored later, without exposing the object's internal representation to the code managing the history.

### Main participants

- **Originator:** The object whose state is saved.
- **Memento:** Stores a snapshot.
- **Caretaker:** Keeps snapshots and decides when to restore them.

### JavaScript example

```javascript
class Memento {
  constructor(content) {
    this.content = content;
  }

  getState() {
    return this.content;
  }
}

class Document {
  constructor() {
    this.content = "";
  }

  write(content) {
    this.content = content;
  }

  save() {
    return new Memento(this.content);
  }

  restore(memento) {
    this.content = memento.getState();
  }

  show() {
    console.log(this.content);
  }
}

class History {
  constructor() {
    this.snapshots = [];
  }

  save(memento) {
    this.snapshots.push(memento);
  }

  undo() {
    return this.snapshots.pop();
  }
}

const doc = new Document();
const history = new History();

doc.write("Hello");
history.save(doc.save());

doc.write("Hello World");
history.save(doc.save());

doc.write("Hello World!");

doc.restore(history.undo());
doc.show(); // Hello World
```

### Backend use cases

- Undo/redo functionality.
- Document version history.
- Saving and restoring editor state.
- Capturing configuration snapshots.
- Recovering a workflow from a saved checkpoint.

### When to use it

Use Memento when you need to capture and restore previous object states while keeping snapshot details separate from the caretaker.

### Remember

**Memento = Remember a previous state so you can restore it.**

---

## 9. Template Method

### Simple analogy

Tea and coffee follow a similar recipe: boil water, add the main ingredient, pour into a cup, and serve. Some steps differ, but the overall process stays the same.

### Definition

Template Method defines the skeleton of an algorithm in a base class. Subclasses customize selected steps without changing the overall sequence.

### Main participants

- **Abstract/base class:** Defines the template method and shared steps.
- **Concrete subclasses:** Implement or override selected steps.

### JavaScript example

```javascript
class DataImporter {
  import() {
    const rawData = this.read();
    const validData = this.validate(rawData);
    const transformed = this.transform(validData);
    this.save(transformed);
  }

  read() {
    throw new Error("read() must be implemented");
  }

  validate(data) {
    return data.filter(Boolean);
  }

  transform(data) {
    return data;
  }

  save(data) {
    console.log("Saving", data);
  }
}

class CsvImporter extends DataImporter {
  read() {
    return ["row1", "row2", ""];
  }

  transform(data) {
    return data.map(row => row.toUpperCase());
  }
}

new CsvImporter().import();
```

### Backend use cases

- File import pipelines: Read → Validate → Transform → Save.
- Report generation.
- Common payment workflows with customizable steps.
- ETL (extract, transform, load) processes.

### When to use it

Use Template Method when multiple workflows share the same overall sequence but differ in a few steps.

### Remember

**Template Method = Same recipe, customizable steps.**

---

## 10. Visitor

### Simple analogy

A visitor goes to different places and performs an operation appropriate to each place. The places remain the same, but you can introduce new visitors that perform new operations.

### Definition

Visitor separates operations from the object structures on which they operate. It lets you add new operations without changing the element classes, provided those classes support accepting visitors.

### Main participants

- **Visitor:** Declares an operation for each supported element type.
- **Concrete visitor:** Implements those operations.
- **Element:** Defines an `accept(visitor)` method.
- **Concrete elements:** Call the matching visitor method.

### JavaScript example

```javascript
class PhysicalProduct {
  constructor(price) {
    this.price = price;
  }

  accept(visitor) {
    return visitor.visitPhysicalProduct(this);
  }
}

class DigitalProduct {
  constructor(price) {
    this.price = price;
  }

  accept(visitor) {
    return visitor.visitDigitalProduct(this);
  }
}

class TaxVisitor {
  visitPhysicalProduct(product) {
    return product.price * 0.18;
  }

  visitDigitalProduct(product) {
    return product.price * 0.12;
  }
}

const products = [
  new PhysicalProduct(1000),
  new DigitalProduct(1000)
];

const taxCalculator = new TaxVisitor();

for (const product of products) {
  console.log(product.accept(taxCalculator));
}
```

*The tax rates above are fictional and are only for demonstrating the pattern.*

### Backend use cases

- Compiler operations on syntax-tree nodes.
- Generating reports for different entity types.
- Applying operations to a stable set of object types.
- Validating or transforming different node types.

### When to use it

Use Visitor when the element types are relatively stable but you expect to add many new operations across those types.

### Limitation

Adding a new element type usually requires updating every visitor. Visitor is therefore less suitable when the set of element types changes frequently.

### Remember

**Visitor = Add new operations across different object types.**

---

## 11. Interpreter

### Simple analogy

You teach a robot a tiny language. It learns that `+` means addition and `-` means subtraction, then follows those rules to evaluate expressions.

### Definition

Interpreter represents a grammar as objects and evaluates sentences or expressions in that grammar.

### Main participants

- **Abstract expression:** Common interpretation operation.
- **Terminal expression:** Represents basic values or grammar symbols.
- **Non-terminal expression:** Represents rules composed of other expressions.
- **Context:** Holds information needed during interpretation, when required.

### JavaScript example

This example evaluates a manually constructed expression tree for `10 + 5 - 3`.

```javascript
class NumberExpression {
  constructor(value) {
    this.value = value;
  }

  interpret() {
    return this.value;
  }
}

class AddExpression {
  constructor(left, right) {
    this.left = left;
    this.right = right;
  }

  interpret() {
    return this.left.interpret() + this.right.interpret();
  }
}

class SubtractExpression {
  constructor(left, right) {
    this.left = left;
    this.right = right;
  }

  interpret() {
    return this.left.interpret() - this.right.interpret();
  }
}

const expression = new SubtractExpression(
  new AddExpression(
    new NumberExpression(10),
    new NumberExpression(5)
  ),
  new NumberExpression(3)
);

console.log(expression.interpret()); // 12
```

### Backend use cases

- Small domain-specific languages (DSLs).
- Business rule engines.
- Search-filter expressions.
- Mathematical expression evaluators.
- Query or configuration expression processing.

### When to use it

Use Interpreter when you need to evaluate a small, well-defined language or grammar. For complex languages, a proper parser and abstract syntax tree (AST), or an established parsing library, is usually more appropriate.

### Remember

**Interpreter = Understand and evaluate a language.**

---

## 12. Quick comparison

| Pattern | Main purpose | Easy memory trick |
|---|---|---|
| Observer | Notify interested objects about an event | Publisher notifies subscribers |
| Strategy | Swap between algorithms | Choose how to do it |
| Command | Represent a request as an object | Package an action |
| Chain of Responsibility | Pass a request through handlers | Pass it along |
| State | Change behavior based on current state | Behavior follows condition |
| Iterator | Traverse a collection | Give me the next item |
| Mediator | Coordinate communication | One middleman |
| Memento | Save and restore state | Save point / undo |
| Template Method | Fix an algorithm's sequence, customize steps | Same recipe, different steps |
| Visitor | Add operations across object types | New operation visits objects |
| Interpreter | Evaluate a defined language | Understand the expression |

### Commonly confused pairs

#### Strategy vs State

- **Strategy:** The caller chooses an algorithm, such as standard or express shipping.
- **State:** The object's current condition determines its behavior, such as Pending or Shipped.

#### Observer vs Mediator

- **Observer:** One publisher notifies multiple subscribers about an event.
- **Mediator:** A central object coordinates interactions among multiple objects.

#### Command vs Strategy

- **Command:** Represents an action/request, such as cancel an order.
- **Strategy:** Represents an algorithm, such as calculate a shipping fee.

#### Decorator vs Chain of Responsibility

- **Decorator (Structural):** Wraps an object to add responsibilities.
- **Chain of Responsibility (Behavioral):** Passes a request through handlers.

#### State vs Memento

- **State:** Controls behavior based on the current state.
- **Memento:** Saves a snapshot so an earlier state can be restored.

#### Template Method vs Strategy

- **Template Method:** Uses inheritance; the base class controls the algorithm's sequence.
- **Strategy:** Uses composition; a strategy object supplies an interchangeable algorithm.

#### Visitor vs Interpreter

- **Visitor:** Adds operations to an existing set of element types.
- **Interpreter:** Defines and evaluates expressions in a grammar.

---

## 13. Interview revision checklist

Try answering these without looking at the notes:

1. What problem does each of the 11 behavioral patterns solve?
2. What are the Subject and Observer?
3. How does Strategy help replace large conditional blocks?
4. What are the Receiver and Invoker in Command?
5. How does a handler pass a request to the next handler?
6. How is State different from Strategy?
7. What does an iterator's `next()` method return?
8. How does Mediator reduce coupling between objects?
9. What are Originator, Memento, and Caretaker?
10. What is the Template Method, and which steps can subclasses customize?
11. Why is Visitor best when element types are relatively stable?
12. What is the difference between terminal and non-terminal expressions in Interpreter?

## Final memory map

- **Observer:** Notify.
- **Strategy:** Choose an algorithm.
- **Command:** Package an action.
- **Chain of Responsibility:** Pass a request.
- **State:** React to the current condition.
- **Iterator:** Traverse items.
- **Mediator:** Coordinate communication.
- **Memento:** Save and restore.
- **Template Method:** Keep the process structure.
- **Visitor:** Add operations to object types.
- **Interpreter:** Evaluate a language.

**Study tip:** For each pattern, remember the problem it solves first. Then learn its participants and code structure. In interviews, explain why you would choose the pattern and what trade-offs it introduces—not just its definition.
