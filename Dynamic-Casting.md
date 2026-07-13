# SystemVerilog Dynamic Casting and Class Handle Concept - Quick Notes

## 1. Parent and Child Class Assignment

In SystemVerilog:

* **Child class object → Parent class handle** is allowed automatically (upcasting).

Example:

```systemverilog
parent p;
child c;

c = new();
p = c;   // Allowed
```

Reason:
A child object contains all parent class properties, so it is safe to access it through a parent handle.

---

* **Parent class handle → Child class handle** is not allowed directly (downcasting).

Example:

```systemverilog
parent p;
child c;

c = p;   // Not allowed
```

Because the parent object may not contain child-specific properties.

For downcasting, use `$cast()`.

```systemverilog
if($cast(c,p))
   // Cast successful
else
   // Cast failed
```

---

## 2. Dynamic Casting ($cast)

`$cast()` is a runtime type check used to convert a base-class handle into a derived-class handle.

Syntax:

```systemverilog
$cast(destination_handle, source_handle);
```

Example:

```systemverilog
parent p;
child c;

p = new child();

if($cast(c,p))
   $display("Success");
```

The cast succeeds because the actual object stored in `p` is a child object.

---

## 3. Meaning of `p = new child();`

```systemverilog
parent p;

p = new child();
```

This means:

1. Create one object of type `child` in memory.
2. Store its reference/address in the parent handle `p`.

It does **not** create two objects.

Memory:

```
        Heap Memory

     +----------------+
     | child object   |
     |----------------|
     | parent data    |
     | child data     |
     +----------------+
            ^
            |
            p
```

`p` is a parent handle, but the actual object is a child.

---

## 4. After Dynamic Casting

```systemverilog
child c;

$cast(c,p);
```

Now both handles point to the same object.

```
        Heap Memory

     +----------------+
     | child object   |
     |----------------|
     | parent data    |
     | child data     |
     +----------------+
        ^          ^
        |          |
        p          c
```

There is still only **one object**.

---

## 5. Handle vs Object

Important difference:

* **Handle** = reference/pointer used to access an object.
* **Object** = actual memory created using `new()`.

Example:

```systemverilog
child c;
```

Only creates a handle.

```systemverilog
c = new();
```

Creates an object.

---

## 6. UVM Usage

In UVM, generic handles are often used:

```systemverilog
uvm_sequence_item req;
my_transaction tr;
```

The sequencer sends a base-class transaction:

```systemverilog
seq_item_port.get_next_item(req);
```

The driver converts it to the actual transaction type:

```systemverilog
$cast(tr, req);
```

No new object is created. The driver gets another handle pointing to the same transaction object.

---

## Key Rules to Remember

1. Child → Parent assignment:

   * Automatic
   * Safe
   * Called upcasting

2. Parent → Child assignment:

   * Not automatic
   * Requires `$cast()`
   * Called downcasting

3. `$cast()`:

   * Does not create objects
   * Only changes the handle view
   * Checks type compatibility at runtime

4. `new child()`:

   * Creates one child object
   * Parent and child handles can reference the same object
