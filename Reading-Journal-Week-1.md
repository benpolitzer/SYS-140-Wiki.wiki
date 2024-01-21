### **Number Systems - Decimal, Binary, Octal, and Hexadecimal**

* a base or a radix can be defined as the number of digits or a combination of digits and letters that a system of counting uses to represent certain numbers
  * Base 10 - Decimal
  * Base 2 - Binary
  * Base 8 - Octal
  * Base 16 - Hexademical
* Zero is the place-holding value for all number systems above
* How does one build a number system?
  * Add another digit to the left or right once you run out of unique symbols
  * Continue until all unique symbols on the right side have been used and then do the same thing on the left
  * When both sides have used all symbols, make them both 0 and then add another 1 to the left
* 4 by itself represents what it says but in the case of 24, there are two digits which means the left digit is counting by 10’s and the right digit is counting by 1’s
* The binary system is based on two digits and each position is worth double the previous position
* Binary and decimal are similar
  * Right digit says what it means
  * Nest one is two times the precious one
  * Beyond that, 4 times and so on

***

## **Hexadecimal Notation**

* Hexadecimal uses digits 0-9 along with characters starting from A to F 
  * Altogether there are 16 different values
  * One single hexadecimal digit can be represented by four binary digits

![Hexadecimal and Binary](https://github.com/benpolitzer/SYS-140-Wiki/assets/122931179/4d34009d-d030-4ad9-b8f6-7b8d04dade66)

* Java and C use 0x or 0X to represent hexadecimal numbers
  * For example, 0xa8b3d is the same as 0xA6B3D
* To convert hexadecimal to binary…
  * Split the binary digits into 4-bit groups
    * If the number of bits is not a multiple of 4, pad the leftmost group with 0s

***

## **Binary Numbers and Base Systems as Fast as Possible**

* Binary System
  * Data represented in 1s and 0s
  * It is a multiplication and addiction process
  * (1 x 128) + (1 x 16) + (1 x 8) + (1 x 2) + 1 = 155
* Decimal System
  * Base 10
  * Positional notation/adding new digits after using all unique ones
* Other Base Systems
  * There are systems that use base 2, base 8, and base 12
  * Base 8 and base 12 are superior due to being more divisible
* Alphanumeric Characters
  * Used to represent numerals higher than 9
  * Letters can be used to represent numbers higher than 9
* URL Shorteners
  * Alphanumeric characters are used in this process
  * The jumbled characters in URLs represent large numbers using alphanumeric characters and other number systems 

***

## **Signed and Unsigned Numbers**

* Computers use binary to store and process information
* 59 in binary is 111011
* A computer “Word” is a unit of data defined with a bit length that a CPU can process all in one go
* The right mist bit of a binary word is the least significant whereas the left most is the most significant bit
* Assuming we have 32 bits, every number between 0 and 2 to the 32-1 will map to a unique bit pattern
* In Two’s complement encoding, the most significant bit has a negative weight which means all negative numbers will have 1 in the most significant bit
  * This is known as the sign bit
* To convert an unsigned number with w-bits to a number with more than w-bits, add 0s to the left
* To convert a two’s complement number with w bits, sign extension can be used


