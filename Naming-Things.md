Names (for topics or people) are very useful as identifiers but are not quite as simple as we programmers would like.

- To have name acts as identifiers, we want them to be URL-safe, Hashtaggable, preferably unique, and case-insensitive.
- But real-world human-readable names require case-preservation (eg: "AT&T") and special characters (eg: "C++ 20").

This is how others have attempted solving this:

- Wikipedia uses escape characters that make names/identifiers hard to manually type. Eg: `https://en.wikipedia.org/wiki/Zorn%27s_lemma` or `https://en.wikipedia.org/wiki/C%2B%2B`
- Usenet groups used [a custom naming scheme](https://news.novabbs.org/usenet/article-flat.php?id=34&group=news.announce.newgroups#34) with short names with periods and hyphens.

This is why, currently our Topic and People schema have two attributes: `name` (unique, URL-safe identifier) and `hname` (case-preserving, human-preferable, duplicate-allowing names with special characters).

Another problem of disambiguation arises because the real-world relationships between things and names can be many-to-many.

- Some things have more than one names.
- Some things have no well-defined name and may require an entire phrase to communicate.
- Some names refer to more than one things.

Then there are other issues with human-recognizable names:
- How to support multiple languages and scripts/alphabets/characters?
- Who assigns and maintains these names and what are their incentives?
- 

Then there are the issues of taxonomy which, in our case, applies to naming of topics or concepts, but not to naming of people. The simplest taxonomy is a hierarchy (eg: `comp.lang.python`). We currently keep a "parent" attribute in Topic scheme. But this too makes many assumptions:

- Should topic names always fully-specified like `math.algebra.quadratics` or just `quadratics`? This affects brevity and ease of use v/s uniqueness and disambiguation.
- Taxonomy maintenance, even for a hierarchy, is not easy:
  - When does a concept/subtopic deserve its own topic-name?
  - What happens when topics get merged or retired?
  - Is the parent-child relationship an "is-a" relationship (like `nations/india`) or an "includes" relationship (like `math/algebra`)?
  - Should we use period as the separator or slash?

[Newsgroups](https://www.big-8.org/wiki/Big-8_Usenet_hierarchies) are quite nice, but the taxonomy is not granular enough for us to build a universal knowledge graph. For eg: there is [no name yet](https://news.novabbs.org/usenet/article-flat.php?id=34&group=news.announce.newgroups#34) for quadratic equations. Also, everything other than Big-8 (comp, humanities, misc, news, rec, sci, soc, and talk) is shoved into the alt.* hierarchy (the historical reason for that is European networks did not want to pay for groups like religion or racism).

