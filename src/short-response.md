# Short Response

## Question 1

For each scenario, identify whether the relationship is **inheritance** or **composition**, and provide a brief explanation.

For example, a `Notification` and an `EmailNotification` have an inheritance relationship because "an email notification is a type of notification". Meanwhile a library and a book have a composition relationship because "a library has many books".

1. A `House` class and a `Room` class
2. A `Bicycle` class and a `Vehicle` class
3. A `School` class and a `Teacher` class
4. A `Penguin` class and a `Bird` class
5. A `Order` class and an `OrderItem` class
6. A `CheckingAccount` class and a `BankAccount` class

### Response 1

1. Composition because a house has many rooms.
2. Inheritance because a bicycle is a type of vehicle.
3. Composition because a school has many teachers.
4. Composition because a penguin is a type of bird.
5. Composition because an order has multiple items.
6. Inheritance because a checking account is a type of bank account.

Thank you for coming to my Ted Talk.

---

## Question 2

When designing a class, you must decide which properties should be **public** and which should be **private**.

a) What is the purpose of making a property private?

b) In the `Library` class from Problem 2, the `books` and `checkedOut` arrays are private while the `name` property is public. Explain why this design choice makes sense. What could go wrong if `books` and `checkedOut` were public?

### Response 2

a) The purpose of making a property private is that it limits how it can be changed and enforces enncapsulations this causes their to be less bugs in the code.

b) The `name` property is public because it doesn't change anything or affect anything whereas the `books` and `checkedOut` are private because we don't want external code modifying those arrays which can cause bugs. Leaving the `books` and `checkedOut` properties public can lead to things like a book being in 2 arrays at the same time, or a book's available status not matching the location. Keeping them private allows all changes to be controlled through methods implemented in the class.

---

## Question 3

The following `BankAccount` class does **NOT** demonstrate good encapsulation. Review the code and answer the questions below.

```js
class BankAccount {
  constructor(ownerName, initialBalance) {
    this.ownerName = ownerName;
    this.balance = initialBalance;
    this.transactions = [];
  }

  deposit(amount) {
    this.balance += amount;
    this.transactions.push({ type: "deposit", amount });
  }

  withdraw(amount) {
    this.balance -= amount;
    this.transactions.push({ type: "withdrawal", amount });
  }
}

// Example usage that demonstrates the problem:
const account = new BankAccount("Alice", 1000);
account.balance = 1000000; // Uh oh! Anyone can modify the balance directly
account.transactions = []; // Uh oh! Transaction history can be erased
```

a) Identify which properties should be made private and explain why.

b) Rewrite the `BankAccount` class with proper encapsulation. Include:

- Private properties where appropriate
- Getter methods to access private data
- Any necessary modifications to existing methods

c) Explain why the `withdraw` method in the original code has a logic flaw, and fix it in your rewritten class.

### Response 3

a) `balance` and `transactions` should be made private because we don't want external code changing the balance or transaction history.

b) Your rewritten class...

```js
class BankAccount {
  #balance;
  #transactions;
  constructor(ownerName, initialBalance) {
    this.ownerName = ownerName;
    this.#balance = initialBalance;
    this.#transactions = [];
  }

  deposit(amount) {
    if (amount <= 0) return false;
    this.#balance += amount;
    this.#transactions.push({ type: "deposit", amount });
  }

  withdraw(amount) {
    if (amount > this.#balance) {
      console.log("Withdrawal failed. Not enough funds.");
      return false;
    }
    this.#balance -= amount;
    this.#transactions.push({ type: "withdrawal", amount });
    return true;
  }
  getBalance() {
    return this.#balance;
  }
  getTransactions() {
    return [...this.#transactions];
  }
}
```

c) The flaw in the withdrawal method was that it would allow you to make a withdrawal without checking if there is enough money to withdraw in the account. This can result in negative balances.
