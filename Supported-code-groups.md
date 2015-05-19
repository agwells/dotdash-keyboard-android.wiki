### In-app cheat sheet

If you're actually using DotDash keyboard right now, just swipe up off of the keyboard to launch DotDash's cheat sheet, which will show you all the supported code groups.

### Introduction

DotDash Keyboard uses International Morse code, cribbed mainly from [Wikipedia](http://en.wikipedia.org/wiki/Morse_code#Letters.2C_numbers.2C_punctuation). This is actually English language International Morse Code as [defined by the International Telecommunications Union](https://www.itu.int/rec/R-REC-M.1677-1-200910-I/en), plus a few punctuation marks that are not official but are widely recognized.

Because official and even unofficial conventional Morse code is rather incomplete compared to a computer keyboard, I've also invented a number code groups to try to reach feature parity with a standard computer keyboard. As a result, DotDash is the first Morse code keyboard I'm aware of, that allows you to program in Morse code.

The most important minor variation is the use of the *AA* prosign (.-.-) as an "Enter" key. This acts exactly the same as pressing the "Enter" or "Go" button in a normal Android soft keyboard. Depending on application context, it will either insert a newline, or submit what you've currently typed. (You can change this to *AL* (.-.-..) from the settings menu.)


### Letters

A | . - | B | - . . . | C | - . - .
|:---:|:---|:---:|:---|:---:|:---
D | - . . | E | . | F | . . - .
G | - - . | H | . . . . | I | . .
J | . - - -| K | - . - | L | . - . .
M | - - | N | - . | O | - - -
P | . - - . | Q | - - . - | R | . - .
S | . . . | T | - | U | . . -
V | . . . - | W | . - - | X | - . . -
Y | - . - - | Z | - - . .

### Numbers

| 0 | - - - - - | 5 | . . . . . |
|:---:|:---|:---:|:---|
| 1 | . - - - - | 6 | - . . . . |
| 2 | . . - - - | 7 | - - . . . |
| 3 | . . . - - | 8 | - - - . . |
| 4 | . . . . - | 9 | - - - - . |

### Punctuation

| Symbol | Name | Code Group |
|:---:|:---|:---|
| ' | Apostrophe | . - - - - . |
| @ | At sign | . - - . - . |
| & | Ampersand | . - . . . |
| : | Colon | - - - . . . |
| , | Comma | - - . . - - |
| $ | Dollar sign | . . . - . . - |
| = | Equal sign | - . . . - |
| ! | Exclamation mark | - - - . or - . - . - - |
| - | Hyphen | - . . . . - |
| ( | Open parenthesis | - . - - . |
| ) | Close parenthesis | - . - - . - |
| . | Period | . - . - . - |
| + | Plus sign | . - . - . |
| ? | Question mark | . . - - . . |
| " | Quotation mark | . - . . - . |
| ; | Semicolon | - . - . - . |
| / | Slash | - . . - . |
| \_ | Underscore | . . - - . - |

### Custom additions

I use Dot Dash Keyboard as my **only** keyboard on my Android phone, and have been since January 2012. One of the first things I noticed was how incomplete Morse code is. So I've invented code groups to support all of the punctuation marks on a standard QWERTY keyboard.

| Symbol | Name | Code Group | Prosign | Mnemonic|
|:---:|:---|:---|:---:|:---|
| \n | Enter | . - . - | AA | AA prosign customarily represents "end of line"
| \n | Enter | . - . - . . | AL | A user requested support for the AL prosign for enter as well.
| # | Hash | . . . . - - | HM | **H**ash **M**ark
| ^ | Caret | . - - . . - . | PO | **P**ower **O**f
| ~ | Tilde | . . . - - . - | SQ | **SQ**uiggle
| % | Percent | . - - . . - . | PR | **P**e**R**cent
| \| | Pipe | . - - . . . | PI | **PI**pe
| \ | Backslash | . - . . - | EX | Reverse of forward-slash (XE - . . - .)
| * | Asterisk | - . - . - | KA | Similar to + (. - . - .)

The code groups for matching bracket characters, follow the pattern set by the official code group for parentheses; the code group for the opening symbol is the same as the code group for the closing symbol, but short one signal.

| Symbol | Name | Opening | Closing | Prosign | Mnemonic
|:---:|:---|:---|:---|:---:|:---
| \( \) | Parentheses | - . - - . | - . - - . - | KK | Defined by ITU
| \[ \] | Square brackets | . . - . . | . . - . . - | UU | Shaped a bit like a U
| { } | Curly brackets | . - - . - | . - - . - - | WW | Shaped a bit like a W
| \< \> | Pointy brackets | - - . - - | - - . - - . | GG | **G**reater than