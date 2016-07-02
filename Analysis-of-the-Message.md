# Some Analysis of the Message from Receivers Point of View by Simple Python Decoder

For a message from ET it is useful to first obtain a graphical representation. This is done
by translating the numbers into floats and fill up the missing numbers by NaNs. The decomposition
into different lines is of course arbitrary. But it helps to see the gate-pictures or some other
regular structures which provides a first orientation for at least a human receiver ;-).

![message picture](https://github.com/joha2/cosmicos/blob/master/wiki_images/COS_message_picture.png)

Notice that the picture lies at the fork repo for now. The link may be changed after it is merged.

Another type of analysis to check whether the message contains a language (natural or constructed) is
to see if it obeys Zipf's law (at least approximately): This means if one counts the words (after setting `2`,
`3` and combinations of them as separators) and ranks the words corresponding to their frequency one should obtain
a power law (an approximate line in a log-log plot). There are a few drawbacks in this analysis: 
* Zipf's law in this context is not fully understood. 
* According to Wikipedia the power law is only an approximation of the [Yule–Simon distribution](https://en.wikipedia.org/wiki/Yule%E2%80%93Simon_distribution). 
* Since the description of Zipf's law is not very exact it is not sure that the decoders implements it in the correct manner. 
* What does the picture **mean**?

(**TODO** put comparisons of natural english/german/random/source text into the picture)

![message picture](https://github.com/joha2/cosmicos/blob/master/wiki_images/COS_zipfs_law.png)

Notice that the picture lies at the fork repo for now. The link may be changed after it is merged.
