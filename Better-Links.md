This is part of [my notes](https://github.com/learn-awesome/learndb/wiki) as I attempt to build the domain model of [humanity's universal learning map](https://github.com/learn-awesome/learndb) using first principles:

- [Naming Things](Naming-Things) (Topics and People)
- [Better Links/URLs](Better-Links)
- Learning Resources, i.e. [Items](Items)


***


I wrote about the [problem of names](Naming-Things). Next, let's deal with links or URLs.

An [Item](Items) (a learning resource) needs to includes links to multiple artifacts. But I do not find plain HTTP URLs adequate. We need links to do more for us:

- A link should indicate the learning media type (eg: _book_/_course_/_video_/_game_/_meetup_ etc)
- A link should be (optionally) durable. It should include the artifact's content-hash (eg: IPFS or MD5) for integrity checks and fetch from alternate sources (like SciHub or IPFS or Libgen or Wayback Machine) 
- Link should optionally indicate the target's open-access or user-friendliness: 
    - Does it require login or signup?
    - Does it require a payment?
    - Does it require enabling ads?
    - Does it require Javascript?

And despite all the above, we want the links to be web-compatible. We don't want to invent new protocols or URI-schemes like `at://` or `ipfs://`.

The easiest solution here seems to be similar to what WaybackMachine does. For example: `http://web.archive.org/web/20231001153728/https://learnawesome.org/`