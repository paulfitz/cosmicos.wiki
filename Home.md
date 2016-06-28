# Welcome to the cosmicos wiki!



# Some Questions 

(feel free to remove if this is not the appropriate place for asking them)

In the following I want to ask some questions about CosmicOS.
Sorry for using this Wiki for questions with maybe an obvious answer.
I thought it is the right place to ask such questions, instead of writing an email.

## Unary:
* Why did you name this operator unary? I thought an "unary" operator has only one operand? The unary operator in cosmicos has arbitrarily many operands.
* Why is "unary" not defined by "intro"?
* Did you use "unary" as some kind of of "no-op" operator?

## Message:
* Did you ever hand the message over to some person which should decode it like the test message in the METI initiative (i.e. without any knowledge of it)?
* Is it possible to decode the message in an automated way (without to many assumptions)?
* Would it be a good idea to use blocks like in the METI initiative consisting of 8 numbers (for redundancy reasons) to encode your `0`, `1`, `2`, `3` alphabet?
* Would it also be possible to encode the "end-of-command" `;` by another value instead of using `(())` or `2233` (e.g. `4`)?
* When I tried to decode your message without putting to much knowledge into the decoder, I first tried to find the separators. I saw that `2` and `3` appear
  nearly equally often and therefore are good candidates for separators. When I substituted them `2` -> `(` and `3` -> `)` I wondered why the line statements
  themselves were not embraced by `()`. I also wondered what the expression `0()` means. Could you please explain your encoding philosophy a bit more?
* Why did you start the message with this is:int stuff? Isn't it more intuitive to start with comparisons and afterwards do this "number", "square", "prime" stuff?
  (I know in a C++ program one writes `int a = 1` before using `a` ;-))
* Did you already think about redundancy in the message body in case there are some signal errors?

## Real numbers:
* I wondered why you care about real numbers? Is it not possible to rewrite all floating point (rational) numbers into the form (div int int)?
* Natural constants like pi, e, and sqrt(2) can be formulated recursively (by using the appropriate series representations)
  Perhaps one can introduce an approximation operator which approximates the result by a (div int int) form?
* Do you already have a symbol for infinity or is there an implementation for limiting procedures?

## `Cosh.js`:
The cosh seems not to work correctly for me:

	cosmicos> (< 3 4)
	1
	cosmicos> (< 4 3)
	Problem with 0 (intro)

What did I do wrong?

