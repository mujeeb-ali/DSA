<img src=".github/readme-banner.svg" width="100%" alt="DSA Labs · Java, Arrays, Algorithms">

# Data structures and algorithms

Ten lab folders and two assignments from my DSA coursework. The Java exercises are grouped by lab, so you can run a single example without building the full collection.

## Trace the array exercise

The first two rows in `NoDuplicate.java` contain the same five values in opposite orders. After scanning both, the output still starts with `1 2 3 4 5`.

```mermaid
flowchart LR
A[Read next value] --> B{Already stored?}
B -->|Yes| C[Skip]
B -->|No| D[Append to result]
```

## Run your first exercise


```sh
git clone https://github.com/mujeeb-ali/DSA.git
cd DSA
```

With a JDK installed, run these commands from the repository root.

```sh
cd LABs
javac Lab_1/NoDuplicate.java
java Lab_1.NoDuplicate
```

[NoDuplicate.java](LABs/Lab_1/NoDuplicate.java) declares the package `Lab_1`. Run the class from its parent folder so Java can locate it.

## Browse the coursework

- [Lab 1](LABs/Lab_1) includes array exercises and an odd/even series.
- [All ten labs](LABs) are numbered from `Lab_1` through `Lab_10`.
- [Assignment 1](DSA%20Assignment_1) and [Assignment 2](DSA%20ASsignment%202) contain the separate submissions.
