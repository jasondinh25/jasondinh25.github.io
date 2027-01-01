---
title: My First Blog
categories: [Computer Science]
tags: [Personal Website]
math: true
mermaid: true
---


> This is a warning
{: .prompt-warning}

> This is a tip
{: .prompt-tip}

> This is info
{: .prompt-info}

> This is danger
{: .prompt-danger}
<!-- 
{: .prompt-tip}
{: .prompt-info}
{: .prompt-warning}
{: .prompt-danger}
-->

<!-- paste images -->
<img width="2100" height="1422" alt="GA-Tech_Experiential-Path-e1692376799915" src="https://github.com/user-attachments/assets/2cb685c3-fb0f-4261-81b8-5a22b49587e9" />

## The Creation of This Page

Ok, so I'm in the process of making this page and I think it's about done. I'm pretty new to Github so setting this up was different. I used Chirpy, which is like a template that will handle lots of the blog stuff for you.

## Learning Java

I learned a little bit about the Java language today! It's similar to Python in the way it's implemented underneath, where it has to get compiled into bytecode first and then get fed into a virtual machine to get executed. Do I really understand how it works yet? Not really, but what I know now is that the *bytecode* acts as the instruction set for the JVM or Python Interpreter. That's enough for now. It'll make more sense when we get to CS 4240 at GT. But Java was interesting where the main function was actually a method within the "main class". I guess functions don't really exist in **Java** and there's just methods. It's similar to C++ in that it's statically typed and similar to python in it's compilation and object references.

## Testing 

### Math

$$ \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!}(x-a)^n $$

$$ x=\frac {-b\pm\sqrt{b^2 - 4ac}} {2a} $$

### Code
```cpp
int main () {
  Student freshman("Alex", 15, true);
  }
```
```cpp
int main () {
  std::cout << "Hello World" << '\n';
  return 0;
  }
```
{: file="main.cpp"}

### Mermaid
<!-- mermaid: true -->
```mermaid
flowchart TD
    A[Fetch] -->|Instruction Address| B[Decode]
    B -->|Instruction|C[Excute]
    C --> |Repeat|A
```
### Tables

| A | B | AND |
|---|---|-----|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |








