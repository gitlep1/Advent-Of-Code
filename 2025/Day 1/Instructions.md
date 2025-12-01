# 🎄**Advent of Code – Instructions**

## 🔐 **Day 1: Secret Entrance**

---

**The Elves have good news and bad news.**

The good news is that they've discovered project management! This has given them the tools they need to prevent their usual Christmas emergency. For example, they now know that the North Pole decorations need to be finished soon so that other critical tasks can start on time.

The bad news is that they've realized they have a different emergency: according to their resource planning, none of them have any time left to decorate the North Pole!

To save Christmas, the Elves need you to finish decorating the North Pole by December 12th.

Collect stars by solving puzzles. Two puzzles will be made available on each day; the second puzzle is unlocked when you complete the first. Each puzzle grants one star. Good luck!

---

## 🧩 **Secret Entrance Puzzle**

You arrive at the secret entrance to the North Pole base ready to start decorating. Unfortunately, the password seems to have been changed, so you can't get in. A document taped to the wall helpfully explains:

> _"Due to new security protocols, the password is locked in the safe below.  
> Please see the attached document for the new combination."_

The safe has a dial with only an arrow on it; around the dial are the numbers **0 through 99** in order. As you turn the dial, it makes a small click noise as it reaches each number.

The attached document (your puzzle input) contains a sequence of rotations, one per line.

A rotation:

- Starts with **L** or **R**
  - **L** = left (toward lower numbers)
  - **R** = right (toward higher numbers)
- Followed by a **distance** representing how many clicks the dial rotates.

### 📘 **Examples**

If the dial is pointing at `11`:

- `R8` → dial points at **19**
- then `L19` → dial points at **0**

Because the dial wraps around:

- Left from `0` → **99**
- Right from `99` → **0**

Another example:

- Starting at `5`
- `L10` → **95**
- then `R5` → **0**

The dial **always starts at 50**.

---

## **📌 Your Task (Quick Summary)**

1. **Read your puzzle input** — this is the list of rotations.
2. **Start the dial at 50.**
3. **Apply each rotation in order**, updating the dial's position each time.
4. **Each time the dial lands on 0 after a rotation, count it.**
5. **Your final count is the password.**

---

## ➡️ **Example Input**

```
L68
L30
R48
L5
R60
L55
L1
L99
R14
L82
```

### **Step-by-step resulting positions**

```
The dial starts by pointing at 50.
The dial is rotated L68 to point at 82.
The dial is rotated L30 to point at 52.
The dial is rotated R48 to point at 0.
The dial is rotated L5 to point at 95.
The dial is rotated R60 to point at 55.
The dial is rotated L55 to point at 0.
The dial is rotated L1 to point at 99.
The dial is rotated L99 to point at 0.
The dial is rotated R14 to point at 14.
The dial is rotated L82 to point at 32.
```

The dial points at **0** exactly **three times** → so the example password is:

```
3
```

---

## 🚀 **Your Mission**

Analyze the rotations in your puzzle input.

### **What is the actual password to open the door?**
