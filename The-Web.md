i've been "on the Web" on a regular basis since about 1996, and i've been building things for the Web in exchange for money on and off since about 1997 (although nowadays mostly "off" — the stuff i work on at the moment is more about metadata and systems architecture). i remember when NCSA Mosaic was *current*; i remember the first time i saw a URL in a TV ad for an ordinary consumer brand (Ford, incidentally); i remember the Browser Wars; i remember the launch of Node; i've even had dinner with Sir Tim Berners-Lee… tl;dr: i've seen things you people wouldn't believe, but more importantly for what follows, i'm confident that i do know a LITTLE bit about the Web.

at its heart, the Web is not Javascript, nor CSS, nor even HTML. it's a network of hypermedia objects joined by a stateless remote-procedure protocol which uses URLs as the means of simultaneously identifying which server to talk to and which object's methods should be called. HTML was, and _arguably_ still is, the nearest thing we have to a standard markup language for hypertext documents, because if you want a network of hypermedia objects, you probably need a hypertext format to express them as — especially in the early 1990s where anything else was a touch too intensive for most people's devices. later, to combat the horrendous crimes against accessible markup that people like me were committing on the daily, we all realised it would be a jolly good idea to introduce a new layer which allowed the prettiness of a web page to be specified independently of its actual meaningful _content_. CSS was and is by no means perfect, but it did actually achieve its goal. it was a point of personal pride that i could take pretty much any PSD that our designers produced, slice and dice it, and produce a website whose HTML was a reasonable and uncomplicated, screenreader-friendly, document-oriented view of whatever the content of each page was, but whose visual rendering was a pixel-perfect match to those Photoshop files. it was rarely _easy_, especially when you had to support, well, any version of Internet Explorer, but it was entirely feasible a decade ago and a lot easier today.

and then there's Javascript.

Javascript, Javascript, Javascript

_say that in front of a mirror three times fast and [Brendan Eich](https://en.wikipedia.org/wiki/Brendan_Eich) appears behind you to express objectionable views about marriage equality_

here's the thing: i have in the past swigged heartily from the Javascript chalice. the potential for _Web technologies_ to make it easier to build apps and especially user interfaces was obvious from a _very_ long way off, and the current crop of frameworks are just the current iteration of that in a long line that includes "DHTML applications" and the use of HTML and Javascript to power interactive TV menus and applets since around the turn of the century. i absolutely recognise the appeal of Javascript here; Visual Basic and Delphi, for example, set out to solve the exact same problem: building desktop apps is hard, especially the UI parts, and manifold across multiple platforms.

but what's any of that got to do with the Web?

the uncomfortable truth is that the needs of developers who are trying to build and operate _apps_ and needs of a global hypermedia network which operates essentially for the betterment of humanity don't actually have much in common. in fact, i would go so far as to say that the introduction of Javascript to the _Web_ was, with the benefit of considerable hindsight, a catastrophic strategic error which is going to be difficult, if not impossible, to fix.

quite besides the point that providing a Turing-complete execution environment on _your_ device for completely random code from third (and fourth, and fifth…) parties is _probably_ a bad idea in principle, there's the more practical aspect that Javascript is used overwhelmingly to do two things:

1. to perform data collection to feed advertising networks
2. to avoid advancing the Web

honestly, we should just drop Javascript from the Web on the grounds of (1) alone. apart from anything else, the only reason the world is so hooked on deeply invasive personalised advertising is because the ad networks stopped offering any other kind to buyers; _contextual_ advertising (you know, like you get in magazines and on TV) used to be a thing online, and it's not especially clear that personalised ads ended up generating better returns in exchange for all that data collection—and i still get Temu ads for things i would  n e v e r  consider clicking through to.

