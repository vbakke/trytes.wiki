# What objectives should we cover?

## Suggested priority?

1. Convert any byte8 to trytes
2. Convert seeds/addresses to binary
3. Convert one byte text to trytes
4. Convert any Unicode text to trytes



## Status
### tryte3
Just to clear: One "IOTA character" (9 + A-Z) is a tryte3. 

IOTA defines `tryte` to be a tryte3. And are saying `2 tryte === 1 byte`. (Not quite right, as we now now.)

### byte8
Bullet point 1. is covered in the current [iota.lib.js asciiToTrytes.js](https://github.com/iotaledger/iota.lib.js/blob/master/lib/utils/asciiToTrytes.js).

But it cannot convert any tryte6 above `LI` back to byte8.
Thus, cannot be used to convert seeds and addresses to binary.

Byte string 'ab' becomes tryte string 'PCQC'.

### seeds and addresses
#### tryte6
Bullet point 2 is not covered, but could be covered by [iota.lib.js asciiToTrytes.js](https://github.com/iotaledger/iota.lib.js/blob/master/lib/utils/asciiToTrytes.js) if we changed the restriction `if (asciiValue > 255) {` to `if (asciiValue >= 27*27) {`, since JavaScript strings* are Unicode, and easily hold the larges tryte6.\
(* and many other languages)


But that would only cover Unicode up to 728, and cannot be used for converting any Unicode text to trytes.

#### tryte5
One could convert the tryte6 strings (like `KB99ZZ`) to tryte5 before converting to byte8, since byte8 can hold the largest tryte5.

It needs some trit fiddling, and requires 5 tryte3 (IOTA chars) to make 3 byte8, and we need padding, as we should be able to convert both 81 and 90 long IOTA trytes.

Downside is: How do we know if the trytes were converted this way.


### ascii text
ASCII, strictly speaking is only below 127 (7 bit), works out of the box.
Even "8 bits ASCII" works, as long as the decoder knows which character set was used. As byte 0xF8 is displayed as ø in Western Europe, and as ř in many Easter European countries.

### Unicode
Unicode is not supported at the moment. 

Using two bytes Unicode*, makes byte string 'ab' into '99PC99QC'

Maybe a UTF-8 like encoding would be the best way. UTF-8 uses one byte for ASCII < 128, and two or more bytes for larger Unicode values. 

This is dynamic, uses minimal space when not needed, and might be a solution. It will require some sort of mark to differ this from a normal string containing a seed.

(* UTF-16 is like UTF-8, it may user more bytes per character. While USC-2 is locked to 2 bytes only, and missing out of some of the uppermost Unicode characters.)