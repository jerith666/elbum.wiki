# Elbum is a web photo album generator

## Usage

See the [README](https://github.com/jerith666/elbum/blob/dev/README.md) for usage instructions.

This page briefly documents ongoing development.

## Desired Features

1. Show EXIF info
1. Support descriptions for albums and/or images
1. Show progress for loading images; see [[Helpful Technical Links#show-loading-progress-for-images]]
1. abandon white placeholder borders and `...`s for thumbnails
1. Slideshow mode

## Known Issues

1. thumbnail page does not scroll all the way to the bottom on iOS
1. if album generation crashes midway through, it can leave empty image files, which fool future generator runs into not regenerating those images, and leave the resulting album with broken images

## [[Helpful Technical Links]]

1. Haskell memory leaks
   1. https://www.well-typed.com/blog/2024/01/ghc-eras-profiling/
   1. https://epicandmonicisnotiso.blogspot.com/2023/04/how-to-avoid-correctness-space-leaks-on.html
   1. https://cs-syd.eu/posts/2023-01-06-a-dancing-space-leak
   1. https://github.com/ndmitchell/spaceleak
   1. https://cs.stanford.edu/~sumith/docs/report-spaceleaks.pdf
   2. https://www.reddit.com/r/haskell/comments/izhq6r/blogpostannouncement_new_library_for/
   3. https://iog.io/en/blog/posts/2020/09/24/being-lazy-without-getting-bloated/
   4. https://stackoverflow.com/questions/61666819/haskell-how-to-detect-lazy-memory-leaks
   5. https://stackoverflow.com/questions/18337833/haskell-how-to-get-rid-of-the-memory-leak
   6. https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/strict.html
   7. https://github.com/jaspervdj/profiteur
   8. https://kodimensional.dev/space-leak
2. Elm animation
   1. https://gitlab.com/avlive/page-transitions-travelapp-elm/-/blob/main/src/Animator/FLIP.elm
   2. https://avlive.gitlab.io/page-transitions-travelapp-elm/