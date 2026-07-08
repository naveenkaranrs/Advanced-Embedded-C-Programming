# 📘 Day 3 - Advanced Embedded C Programming
> Part of my Embedded Systems Learning Journey 🚀

![Embedded C](https://img.shields.io/badge/Language-C-blue)
![STM32](https://img.shields.io/badge/Board-STM32F103RB-green)
![Status](https://img.shields.io/badge/Day-03-orange)

---

# 📚 Topics Covered

- ✅ Memory Management & Pointers
- ✅ Bit Manipulation & Bit Fields
- ✅ Structures, Unions & Enums
- ✅ Function Pointers & Callbacks

---

# 1️⃣ Memory Management & Pointers

## Why Pointers?

Pointers store the memory address of variables instead of actual values.

Embedded systems heavily use pointers because peripherals are controlled through memory addresses.

Example:

```c
int x = 10;
int *ptr = &x;

printf("%d\n", *ptr);
```

Output

```
10
```

Memory Representation

```
Variable x

Address      Value
0x20000000 -> 10

Pointer ptr

Address      Value
0x20000004 -> 0x20000000
```

---

## Pointer Types

```c
int *ptr;
char *cptr;
float *fptr;
void *vptr;
```

---

## Pointer Arithmetic

```c
int arr[5]={10,20,30,40,50};

int *p=arr;

printf("%d\n",*p);

p++;

printf("%d\n",*p);
```

Output

```
10
20
```

---

## Pointer to Pointer

```c
int x=5;

int *p=&x;

int **pp=&p;

printf("%d",**pp);
```

Output

```
5
```

---

## NULL Pointer

```c
int *ptr=NULL;

if(ptr==NULL)
{
    printf("Invalid Pointer");
}
```

---

## Dynamic Memory (Normally NOT Recommended)

```c
int *ptr=(int*)malloc(sizeof(int));

free(ptr);
```

Embedded firmware generally avoids

- malloc()
- calloc()
- realloc()

Reason

- Memory fragmentation
- Unpredictable execution
- Real-time failure

---

# 2️⃣ Bit Manipulation

Embedded programming mostly means changing individual bits.

---

## Set Bit

```c
number |= (1<<3);
```

---

## Clear Bit

```c
number &= ~(1<<3);
```

---

## Toggle Bit

```c
number ^= (1<<3);
```

---

## Check Bit

```c
if(number & (1<<3))
{
    printf("Bit is High");
}
```

---

## Binary Example

```
Value = 13

Binary

00001101

Set Bit 1

00001111

Clear Bit 2

00001011

Toggle Bit 3

00000101
```

---

## Bit Mask

```c
#define LED_PIN (1<<5)

GPIOA->ODR |= LED_PIN;
```

---

# Bit Fields

Instead of wasting memory

```c
struct Flags
{
    unsigned LED:1;
    unsigned Button:1;
    unsigned Error:1;
};
```

Memory

```
LED      1 bit
Button   1 bit
Error    1 bit
```

instead of

```
3 integers

12 bytes
```

---

# 3️⃣ Structures, Unions & Enums

## Structure

Stores multiple variables.

```c
struct Student
{
    int id;
    char name[20];
    float marks;
};
```

Usage

```c
struct Student s1;

s1.id=1;
```

---

## Nested Structure

```c
struct Address
{
    int pin;
};

struct Student
{
    int id;
    struct Address addr;
};
```

---

## Union

All members share the same memory.

```c
union Data
{
    int num;
    float value;
    char ch;
};
```

Memory

```
Only Largest Variable Size Allocated
```

Useful for

- Communication protocols
- CAN
- UART
- SPI
- I2C

---

## Enum

Makes code readable.

```c
enum State
{
    OFF,
    ON,
    ERROR
};

enum State led=ON;
```

Equivalent

```
OFF =0
ON =1
ERROR =2
```

---

# Structure vs Union

| Structure | Union |
|-----------|---------|
| Separate memory | Shared memory |
| Large size | Small size |
| All values valid | Only latest value valid |

---

# 4️⃣ Function Pointers

Stores address of functions.

```c
void hello()
{
    printf("Hello");
}

void (*ptr)();

ptr=hello;

ptr();
```

Output

```
Hello
```

---

## Callback Function

```c
void ButtonPressed()
{
    printf("Button Interrupt");
}

void RegisterCallback(void (*callback)())
{
    callback();
}

int main()
{
    RegisterCallback(ButtonPressed);
}
```

Output

```
Button Interrupt
```

---

## Why Function Pointers?

Used in

- RTOS
- Interrupts
- Drivers
- Bootloader
- HAL Libraries
- State Machines

---

# STM32 Example

```c
HAL_GPIO_WritePin(GPIOA,GPIO_PIN_5,GPIO_PIN_SET);
```

Internally,

```
Application

↓

HAL Driver

↓

Register Driver

↓

GPIO Register

↓

LED ON
```

Many HAL functions internally use callbacks.

Example

```c
HAL_UART_RxCpltCallback()

HAL_GPIO_EXTI_Callback()

HAL_TIM_PeriodElapsedCallback()
```

---

# Interview Questions

### Memory & Pointers

- What is a pointer?
- Why are pointers important in Embedded C?
- Difference between pointer and array?
- What is NULL pointer?
- Why avoid malloc() in embedded systems?

---

### Bit Manipulation

- Difference between |= and &=?
- What is a bit mask?
- How to toggle a GPIO pin?
- Why is bit manipulation faster?

---

### Structures

- Difference between Structure and Union?
- Why use Enum?
- Why use Bit Fields?

---

### Function Pointer

- What is a callback?
- Why are callbacks used?
- Where are function pointers used in STM32?
- Can pointers point to functions?

---

# Mini Practice Programs

## ✅ Program 1

Swap two numbers using pointers.

---

## ✅ Program 2

Count number of set bits.

---

## ✅ Program 3

Create Student structure.

---

## ✅ Program 4

Create LED State enum.

---

## ✅ Program 5

Write callback function.

---

# Real Embedded Applications

| Topic | Used In |
|--------|----------|
| Pointers | Memory-Mapped Registers |
| Bit Manipulation | GPIO, UART, SPI |
| Structures | Peripheral Registers |
| Union | Communication Packets |
| Enum | State Machine |
| Function Pointer | Interrupts, RTOS |
| Callback | HAL Drivers |

---

# Key Takeaways

- Learned pointer fundamentals and memory addressing.
- Practiced pointer arithmetic and pointer-to-pointer concepts.
- Mastered bit manipulation using masks and shifts.
- Understood memory-efficient bit fields.
- Used structures, unions, and enums for organized data.
- Learned function pointers and callbacks used in embedded drivers.
- Connected these concepts to real STM32 firmware development.

---

# Next Day (Day 4)

- 🔹 Storage Classes (`auto`, `static`, `extern`, `register`)
- 🔹 `volatile` and `const`
- 🔹 Preprocessor Directives & Macros
- 🔹 Header Files and Modular Programming
- 🔹 Building Multi-file Embedded Projects

---

## 🛠️ Tools Used

- STM32 Nucleo F103RB
- STM32CubeIDE
- VS Code
- GCC Compiler
- Git & GitHub
- Wokwi Simulator

---

## 📌 Author

**Naveen Karan R S**

B.Tech Electronics & Communication Engineering

Learning Embedded Systems | STM32 | Embedded C | RTOS | IoT

⭐ *If you found this repository useful, don't forget to star it!*
