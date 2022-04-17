I don't think it's difficult to point at where things started to go wrong for the Web. _Wrong_ isn't especially fair: the point at which it stopped being about an interconnected web of hypermedia documents, and instead became about offering and endless carousel of experiences. And I say that as someone who has spent a considerable proportion of my career creating experiences for that very carousel.

The truth is that the standards and software that power the Web today have been for a long time driven by people who would for the most part much rather be using _Web technologies_ to deliver apps to people's devices than they would trying to link information together. And you know what? I _absolutely_ get that. I was squeezing browser engines into places they weren't intended back in the early 2000s, it was all the rage back then—long before Electron was a glint in anybody's eye.

The truth is that Web technologies — HTML5, CSS, JavaScript, and all the various capabilities modern webapps have today — are _great_ for developers. In fact, I would strongly advocate for the big platform vendors (i.e., Apple, Google, Microsoft) to support them as first-class citizens across their platforms so that we can finally get away from running sixteen slightly different copies of CEF concurrently.

_However_, this all comes at a cost. The immense flexibility means every browser tab is a different universe. Just as computing was getting its act together and realising that consistent user experiences were important, the Web came along and gave every designer, developer, marketing exec, and pointy-haired boss a blank canvas to throw whatever they liked at. And Web browsers are now the most complex application we run — for a lot of users, we do _everything_ in them, and if not in a browser, then in a thin veneer over a browser engine. It would be _nice_ to use something that was a tad… lighter, and focussed.

It would be _nice_ if the hypermedia documents I'm browsing did not need Javascript to be usable. In fact, I like my documents a lot more inert than the modern Web tends to be. Obviously, anybody suggesting browsing without Javascript is a relies a lot less than I do on sites that require Javascript in order to go about my day-to-day life.

And what's missing in all a lot of this is the Web's original purpose, which i interpreted Sir Tim's vision as a kind of a cross between Wikipedia, Dropbox Paper, and Github. It's difficult to argue that we don't _need_ good ways to share, collaborate, annotate, verify, cite, and locate information in 2022, and it's difficult to argue that the Web lets us do an especially good job of it today.

Don't get me wrong: I have no desire to throw the baby out with the bathwater here. And of course there is less than zero point in my screaming "stop building Netflixes and Slacks and Discords and horrendous cookie-cutter strobe-laden local news websites!" at anybody. I think all of these things have a place, I just don't necessarily think that the _same_ technology platform can be well-optimised for what it was originally hoped the Web would become _and_ Netflix _and_ Amazon _and_ Twitter _and_ the 48 research tabs you might have open and the Pintrest board and the next-big-Instagram you startup mate wants you to try, and… you get the idea.

And you could say "if you want a slimmed-down Wikipedia interface why don't you just go and <del>marry her</del>  make one", and you would be absolutely correct, but I think misses the point a little bit.  In particular, an successful ecosystem needs to have a _boundary_ to it, however porous that might be.

The Web wasn't the same as Gopher, and BBSes weren't the same as FTP servers, but there was plenty of overlap in the user-base and the applications over time. And the Web is genuinely one of my favourite things, but it's not sacrosanct.

So let's approach things at least a little systematically.

First, our application: collaborative information-sharing. Our Wikipedia-meets-Dropbox Paper-meets-Github. And as decentralised as running a Web server can be.

 But it's important to note that it's a very tiny subset of "all of the things possible on the Web": we're not trying to create a platform that can do all of things the Web can do, but instead a platform that builds on an appropriate selection of Web technologies in order to do some of the things the Web was originally intended to do really well, and has a difference balance of priorities between "consistent user experience", "end-user control", "publisher control", and "platform flexibility" than the Web might.

Next, our constraints: we do this without Javascript, without CSS. But otherwise, HTML5 is good. Reasonably well-understood, a rich array of elements, plenty of parsers and engines. An easy place to start from. By building on a subset of HTML5, existing system-provided engines can be used to get a leg-up.

And indeed, there's no reason to throw away HTTPS either. It's certainly true that the public Internet trust model is broken beyond repair, but at least we can avoid being MITM'd. One problem at a time.

But I degress. HTML-without-Javascript brings with it plenty of challenges: a usable Wikipedia-type experience might be _just about_ achievable, but any Dropbox Paper- or Github-ness is going to be pretty horrible. What I _don't_ want to do is take the Netscape approach of throwing scripting at the problem: then we're back to square one. The point isn't to throw the most generic tool possible at the problem, but the most specific.

So instead we look at this another way: what features would HTML5 (and as a consequence our browser) need _added_ to it in order to support the functionality we're looking for? And what user interface conventions should they have?


