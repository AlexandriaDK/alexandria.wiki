Alexandria supports a simple form of markup. It resembles Wikipedia formatting, but only slightly.

In the future we might support Markdown as well.

Furthermore it would be lovely to have the input fields where Alexandria markup is supported to have better rich text editors, e.g. just being able to prepend a text with @ to get a search suggestion list for the item that should be linked to, with the correct markup added internally.

# Syntax
The simple version is to write e.g. `[[[Peter Brodersen]]]` with three brackets, which links to a search for "Peter Brodersen".

If you want to link directly, the code would be `[[[x#|any text]]]` where "x" is the code for the data type (p=person, g=game, c=convention, cx=cancelled convention, cs=con series, sys=RPG system), and og # is the id for the convention, etc. This direct link also adds the correct class to the HTML link. Tags are linked to using `[[[tag|the tag name`.

## Examples
For Fastaval 2015 the code would be: `[[[c329|Visit Fastaval 2015]]]` = [Visit Fastaval 2015](https://alexandria.dk/en/data?con=329)

For the tag `Aarhus` the code is `[[[tag|Aarhus]]]` = [Aarhus](https://alexandria.dk/en/data?tag=Aarhus)

For the tag `Aarhus` but with the text "Denmark's second largest city" the code is `[[[tag|Aarhus|Denmark's second largest city]]]` = [Denmark's second largest city](https://alexandria.dk/en/data?tag=Aarhus)

