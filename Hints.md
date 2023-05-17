## Lab1 Utils

_In this lab you will learn base method about finishing labs, but useless for os learning_

**sleep**:
  you should know sleep is a systemcall, which been called from user-space to kernel space, see some codes about syscall(not necessary)

**pingpong**:
learn how to use pipe(2 fds, one used for `read`, another for `write`), read, write

**primes**:
  ```
p = get a number from left neighbor
print p
loop:
    n = get a number from left neighbor
    if (p does not divide n)
        send n to right neighbor
  ```
  remember to close useless `fd` after one iteration


**find**:
  read file system definations(file, dir), and borrow codes from `user/ls.c`

**xargs**:
  I skipped this

## Lab2 System calls
_before you start, you can learn how to use gdb in xv6 from [here](https://mit-public-courses-cn-translatio.gitbook.io/mit6-s081/lec03-os-organization-and-system-calls/3.9-xv6-qi-dong-guo-cheng)_

You should know how a syscall originated, just read files mentioned in lab page。
- where is the definition?
- how does it jump into kernel?
- how to interaction datas between user-space and kernel-space?
- how to add my own syscall?

**System call tracing (moderate)**:

You should read Sections 4.3 and 4.4 of Chapter 4 about trampoline
You should finish this function in kernel-space with small amount of coding.


I make implement in where syscalls enter and return.Return value is stored in trampoline->a0.


User `>>` to get nth bit about a integer


_Test trace children will be very time consuming, modify `timeout=30` in `gradelib.py` line428 to pass the grade_



