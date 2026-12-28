# Design

**Content over process.** The idea comes from [one of the posts](content/writing/content-process/index.md), and it holds for the site too. The writing is the "what". The design is the "how", and it has done its job when nobody notices it.

## Principles

1. **The words come first.** A page is its title, its date and its content. Anything else has to help someone read, or it goes.
2. **Two typefaces, two jobs.** The system sans is the voice: everything Will says. Monospace is the record: dates, years and code, the things that are simply so. A date looks the same wherever it appears.
3. **One color, one meaning.** Green means "this is a link" or "you are here". It is green in light and dark, and it is never decoration.
4. **Nothing hidden.** Three links fit on a phone, so they are on the page and not behind a menu. A link in a sentence is underlined, so it doesn't depend on seeing color.
5. **Do to readers as you would have them do to you.** Respect their text size, their theme, their keyboard and their connection. No scripts, no web fonts, no tracking.
6. **Finish, then sign.** Every page ends with *soli deo gloria*. The work is offered, so the details matter, including the ones few people will see.

The one flourish is the bookshelf: covers stand on a common baseline at their own heights, uncropped, the way books do.

## How the code keeps to it

`static/style.css` has four layers, and each may only rely on the ones above it:

1. **Tokens.** Every color is declared once, with its light and dark values side by side.
2. **Page.** The reading column and its spacing.
3. **Prose.** Bare elements, styled for anything Markdown can produce. A new post needs no classes.
4. **Components.** The header, the footer, the dateline, `.posts` and `.shelf`. Each is styled by its own class.

The boundary between the last two is the one to guard. A rule for one page never goes on a bare element, because it will reach into every post.

Before adding something, ask what could be removed instead.
