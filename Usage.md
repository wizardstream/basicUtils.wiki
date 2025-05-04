# Using basicUtils

This page will go through the basic commands provided.

#Basic commands

## 1. Greet
The first command that should be run once `basicUtils` is installed is
```bash
$ basicUtils -greet
# Output: Hello, world!
```
This can be written with a `-greet` or a `-g` and have the same effect.

## 2. dateTime
`dateTime` simply provides the date, and the time. 
```bash
$ basicUtils -dateTime
# Output: 2025-05-04 15:20:39
```
The date and time will change depending on the date and time.
`dateTime` can be written in 2 ways: `-dateTime` and `-dt`.

## 3. Echo
`Echo` is the second simplest, second to `greet`, here. It simply echos what you say (almost as if it was related to `echo` in the terminal).
To use it:
```bash
$ basicUtils -echo Text
# Output: Text
```
It can be written as `-echo` or `-e`.

**NOTE:** As of bU-V.0.0.2 (Version as of writing this) it can't handle spaces. Any spaces must be portrayed with a dash, `-`, or an underscore, `_`.

# Moderate Commands
These commands are slightly more complicated than the first 3, but are still easy to use.

## 1. Random
`random` will use the `secret` module in Python to generate a random hex code.
It takes 1 parameter, `bytes`. This is how large the code is in bytes. A `4 byte` code would be 8 digits long.
```bash
$ basicUtils -random 4
# Output: 43fbaac3
```
It can be written with `-random` or `-rand`.

**NOTE:** `random` has no size limit and any size can be given. Any more than `500000000 bytes` (500 megabytes) is not recommended for light systems.

## 2. Calc
`calc` is a simple, 2 digit calculate capable of multiplication, division, addition, and subtraction.
It is written like this:
```bash
basicUtils -calc [add|sub|mul|div] num1 num2
```
so
```base
$ basicUtils -calc add 5 28
# Output: 33.0
```
The same logic applies to `add`, `sub`, `div`, and `mul`.

It can be written with a `-calc`, `-c`, or a `-maths`.

#Help
If `help` is ever needed, simply use `--help` or `--h`.
```bash
basicUtils --help
```