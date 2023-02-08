## Unicode and Codepoint

We often hear that modern C++ supports Unicode. What does this mean?

Intuitively, this means that a C++ string can contain Unicode [codepoint](https://en.wikipedia.org/wiki/Code_point).  A codepoint is a numberic value that maps to a specific [character](https://en.wikipedia.org/wiki/Character_(computing)), something we can draw.

## UTF-8 Encoding

How many bytes does a Unicode codepoint take? It various with how we encode the sequence of codepoints. A commonly used encoding/decoding algorithm is [UTF-8](https://en.wikipedia.org/wiki/UTF-8), where each codepoint takes one, two, three, or four bytes.

<img width="738" alt="Screenshot 2023-02-07 at 5 08 03 PM" src="https://user-images.githubusercontent.com/1548775/217402628-3f7c2d96-d2bb-41aa-a581-040193eb298d.png">

### UTF-8 is Compatible with ASCII

The one-byte case is for ASCII codepoints. ASCII codepoints range from 0 to 127, which means that if we use 8-bits to save an ASCII codepoint, the high bit has the value 0. Therefore, in UTF-8 encoding, if a byte has high-bit value 0, it is safe for us to use it as an ASCII codepoint.

The ASCII table is as the following.

<img width="738" src="https://web.alfredstate.edu/faculty/weimandn/miscellaneous/ascii/ASCII%20Conversion%20Chart.gif" />

The `$` sign has the codepoint with decimal value 37 and, equivalently, the binary value 00100100, where the high-bit is 0.

### Multiple-byte Codepoints

When we use a modern text editor to type C++ source code, all string literals are encoded in UTF-8.

Consider the following source code.

```c++
std::string s = "olé";
```

The first two letters, `o` and `e`, are in ASCII, so each of them takes one byte in an UTF-8 encoded string.  We are curious to know how many bytes the letter `é` takes in this UTF-8 string.

Let us do the following anatomy.

```c++
strlen(s.c_str()) // returns 4
s.size()          // returns 5
```

We know that `std::string` is an alias of `basic_string<char>`, which represents a sequence of `char`s.  In the above example, `s.size()` includes the terminator `\0`, which is in ASCII because its in the range [0,127], and is, of course, a valid Unicode codepoint.  The rest four `char`s matches `strlen(s.c_str())==4`.

If we print these five bytes (`char`s) one-by-one, we get

```
111 108 195 169 0
```

Look up the above ASCII table, we can see that 111 is `o` and 108 is `l`. The rest two bytes, 195 and 169, before the terminator `\0` must corresponds to the character `é`.  Let us verify the hypothesis.

Converting the decimal values into binary, we get:

195 = 11000011
169 = 10101001

As told by the above UTF-8 encoding table, the prefixes, 110 and 10, match the case of a two-byte codepoint.  So, we can go on taking the parts marked by `x` in the table and put them together.

00011 101001

Converting this binary number into decimal, we get

233

Google "unicode 233" tells us this **is** the codepoint of `é`!



