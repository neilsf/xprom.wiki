Welcome to the XPROM wiki!

# What is XPROM?

XPROM is a cross-compiler that compiles PROMAL source code to 6502 assembly.

# Okay, what is PROMAL?

PROMAL (PROgrammer's Micro Application Language) is a structural programming language by Systems Management Associates. The best resources are found on Cenbe's [PROMAL page](https://www.lyonlabs.org/commodore/onrequest/PROMAL/).

# Is XPROM different to PROMAL?

It is. The primary difference is that while the original PROMAL compiler produced some sort of bytecode that runs in the so called Executive environment, XPROM compiles to pure assembly code that can be assembled and run without PROMAL. This leads to a couple of differences in the language as XPROM's nature is different.

## Indentation

After a lot of pondering, I decided to drop mandatory indentation (PROMAL requires you to use indentation as a language feature just like Python does). The reason is simple: it made grammar parsing very difficult and I wanted a context free way to parse XPROM source code. To overcome this, there are some new keywords: `END IF`, `END FOR`, `END WHILE`, `END CHOOSE` and `END REPEAT`. On the other hand, XPROM source code can be freely indented!

## Variable types

XPROM supports four basic types, just like PROMAL does and they are called the same: `BYTE`, `WORD`, `INT` and `REAL`. The difference is in the latter two: XPROM's ints are 24-bit signed integers (instead of 16) and reals are 5-byte floating-point numbers stored in Excess-128 notation contrary to PROMAL's 6-byte IEEE-format reals. This makes type casting a bit different.

## Libraries

As XPROM doesn't depend on an environment, the `LIBRARY` is auto-included during compilation without the need of an implicit `INCLUDE LIBRARY` statement. `NOREAL` is not necessary because the XPROM compiler can decide what to include in order to make the compiled program as small as possible.

# Getting started
