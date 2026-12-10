# Find the last digit of an integer

<!--
## Sections
- Introduction
- Prerequisites
- First Steps
- Conclusion
-->

## Introduction

Finding the last digit of an integer is an interesting problem to solve for beginners at coding.

To illustrate the problem, let's say a user enters a number like `385`, the program should return `5`. Or a number like `9`, the program should return `9`.

**Example 1:**

```
Input: num = 87
Output: 7
```

**Example 2:**

```
Input: num = 2
Output: 2
```

**Constraints:**
- `0 <= num <= 2^31 - 1` that is positive integers only

## Prerequisites

To follow along with the article you need to have a programming background. This article uses the Go programming language so knowledge of Go will help out. You can familiarise yourself with the language by visiting the [Go Tour page](https://go.dev/tour).

Knowledge of Mathematics and Logic concepts also helps. The article mostly uses mathematical concepts to approach the problem.

You can test the code locally if you have Go installed. If not, you can [download and install Go](https://go.dev). Another way is to use an online tool like [the Go Playground](https://go.dev/play).

## Theory

<!-- Clarify what you mean by last digit of a number. Illustration pointing to the last digit -->

Before we begin, it is important to clarify what is meant by the last digit. The last digit of a number is the right most digit of the number.

![Last digit of a number](https://raw.githubusercontent.com/Marktawa/lastDigit/refs/heads/main/lastdigit.png)

```
  3   8   5
          ↑
     last digit
```

The first step we will take is to think about the formula that finds the last digit of an integer.

The first thing that comes to my mind is making use of the `%` (pronounced modulo) operator. This gives the remainder when you divide a number by another number. For example, `5 / 2 = 2 remainder 1`. Therefore `5 % 2 = 1`.

Now, if you find the modulo when a number is divided by 10, the answer you get is always the last digit of that number.

<!-- Look for supporting theorems -->
Why does this work? Any number can be written in the form
`n = 10 × q + r`, where `0 ≤ r < 10` (this is the
[division algorithm](https://en.wikipedia.org/wiki/Euclidean_division)).
Every digit except the last sits in a tens, hundreds, or higher place, so it contributes a multiple of 10. For example:

```
385 = 10 × 38 + 5
```

The remainder `r` is exactly the last digit.


Thus:

```
89 % 10 = 9
2 % 10 = 2
23005 % 10 = 5
```

## Code

To test this theory in Golang, we can create a program that returns the last digit of a number by finding the modulo 10 of the given number.

Create a file named `main.go` to store your code.
```sh
touch main.go
```

Add the following code to `main.go`:
```go
// Find last digit
package main

import "fmt"

func lastDigit(num int) int {
    return num%10
}

func main() {
    fmt.Println(lastDigit(58))
}
```

Run this code:
```sh
go run main.go
```


It should return the digit `8` which is the last digit of the number `58`.

<!-- Add screenshot -->

### Make the program use user input

We can turn it up a notch by making the program use user input instead of hardcoded numbers like in the previous example.

```go
package main

import "fmt"

func lastDigit(num int) int {
    return num%10
}

func main() {
    var n int
    fmt.Print("Enter an integer: ")
    fmt.Scan(&n)
    fmt.Println(lastDigit(n))
}
```

Run this program and you will see the statement `Enter an integer: `.Seeing this, you should enter a whole number between 0 and 2147483647. <!-- or 0 and 9223372036854775807 if you are using a 64 bit system. -->

The last digit of the number you entered is then returned.

```
Enter an integer: 7089
9
```

## Conclusion

In this article, we learned how to find the last digit of an integer in Go. The key idea is that taking a number modulo 10 always gives its last digit. This works because any integer can be written as `n = 10 × q + r`, where every digit except the last contributes a multiple of 10, leaving the last digit as the remainder `r`.

We then put the theory into practice with a small `lastDigit` function that returns `num % 10`. We first tested it with a hardcoded value, then extended the program to read a number from the user.