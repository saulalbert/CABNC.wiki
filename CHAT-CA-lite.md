[CHAT-CA uses its own version of Jeffersonian symbols and coding standards](http://talkbank.org/CABank/codes.html) to be more robust for computerized analysis. However, given the aims of the CABNC project, it's important that the transcripts are immediately recognizable and (close to) publishable as CA transcriptions in order to engage a community of CA transcriptionists.

This page describes a possible CHAT-CA-lite format that will keep as much of the surface appearance of a Jeffersonian CA transcript while maintaining the possibility of automated conversion to CHAT-CA - and crucially - avoiding introducing ambiguities that would be impossible to rectify algorithmically.

For the moment, this page is just a listing of the issues until a format can be developed.

## Issues for discussion

### Capitalisation: 

Most CA transcripts follow Jefferson in using turn-initial (not sentence initial) capitalization - though not consistently. I've heard this explained  in terms of it being more readable by lay people, but also by CA researchers scanning a transcript visually. However, this introduces significant ambiguities (especially if also marking loudness using capitals too), so the guidelines will request that transcribers do not capitalise turn-initiations. Having said that, the BNC  uses sentence-initial capitalization so to start with, all the automated CHAT-CA files will be capitalised in this way to begin with.

### Round parentheses for doubtful transcriptions: 

I find it useful to keep these - maintaining a collaboratively authored transcript with these 'best guesses' will help with incremental improvements as future transcribers will re-listen knowing what previous transcribes guessed. Also sometimes participants will design talk for indistinctness - this convention reflects that practice. The double parentheses can also be maintained harmlessly (search/replace all parenthesized text with nothing to convert to strict CHAT-CA). CHAT-CA has a code for this (??) - but as a reader of CA transcripts I find that harder to scan as an ambiguous coding - and I think it diminishes the lay readability of the transcript.

### Unit-final intonation: 

In the CA manuals I've read, a period marks unit-final intonation - not necessarily sentence structure and, a '?' marks rising intonation not necessarily interrogative morphosyntax. There are many others in current use - these are very well established conventions, and it seems to me that a simple mapping could be made:

* question mark? =  ⇗rising to high
* comma, = ↗ rising to mid
* underscore_ = → level
* period.  =  ↘ falling to mid

I don't think there's a distinct convention for ⇘ falling to low beyond 'period intonation' in CA other than emphasizing the drop with an within-unit ↓ shift to low pitch. 

All these marks are used unit-finally in CA transcripts - not necessarily turn-finally or sentence finally, so it doesn't make sense to only put them at the end of a turn or sentence as such as they don't reflect syntax or turn structures - just things hearable as unit-ends.

However, there are also widely used CA conventions for pitch variation that use colons and underlines:

* 	fa̲:lling contours underline followed by a colon
* 	ri:̲sing contours take underlined colons
* 	within wo̲::̲rd contours do both.

These could be mapped to ↗ rising to mid and ↘ falling to mid relatively easily. Multiple colons in a row could be easily search/replaced out, so I think all this can be considered non-harmful as I don't think it introduces harmful ambiguities. 

### Latching: 

The equals sign is generally used by heritage CA in place of CHAT-CA's double and triple wavy and triple equals signs. Given the placement of tiers, I don't think all CHAT-CA's differentiations are all necessary for the transcriber to make. A simple search could replace = to ≈ signs, and replace the second of two matched ≈  with a +≈. It would not be much more complicated to search for = or ≈ signs latched across another speaker tier's turn and replace them with ≋ and +≋. I don't think there is a risk of introducing irreconcilable ambiguities by using either = or ≈ in all these cases in CHAT-CA-lite  - but I may have misunderstood something about these distinctions.

### Angle brackets for faster and slower:

These can easily be search replaced with ∆ and ∇- either >matched< (fast/slow), >>doubled<< (faster/slower) and unmatched (e.g. the 'left push' < ) indicating a fast start done as if part of the previous unit/turn. I don't see any unresolvable ambiguities here.

### Quiet talk

I see CA transcripts use °degrees° to mark quiet talk, °°double degrees°° to mark extra quiet talk. This is different from ∬whispers∬ which can be done quite loudly and have a distinctive production from very quiet talk. Again - I don't think there's a problem with search/replacing double to single degrees if necessary.

### Non-standard orthography

I appreciate some of the arguments for it, I use it sparingly myself to mark participants doing 'putting on an accent' but I see no sensible alternative other than requiring standard orthography for CABNC transcripts to remain lexically searchable. Researchers can modify their transcripts to include participant-relevant variations in pronunciation later.

### Loudness with ALL CAPS: 

This is very readable and widely used in CA - It should be straight forward - especially if non-capitalized turn-beginnings are not being used - to search replace strings of caps with ◉ markers, so I don't think this needs to be in the guidelines. There is the issue of proper nouns or pronouns like ◉I◉ being accidentally loud-marked in a search/replace. However this ambiguity could be very significantly mitigated by a search/replace function omitting single-character-capitalisations at word-beginnings and special cases like 'I'. On balance I still think losing ALL CAPS may be a deal-breaker for some CA transcribers.

### Overlap markers next to/within words: 

A simple search/replace can shift all ⌉ ⌈ ⌋ and ⌊ out of any words they intersect with... or a search algorithm could easily be programmed ignore them to recover lexical matches, so I'm not sure specific guidance on that front is necessary.

### Underscores: 

These are used in standard CA to mark emphasis rather than loudness per se - so many follow Jefferson in using them to also mark pitch shifts within words in conjunction with colons as above. They can also be used in combination with ALL CAPS for emphatic shouting as opposed to just loud speech. I'm not sure I see the ambiguities here - more a matter of degrees. Underlined speech is loud/emphatic, ALL CAPS (or ◉) marked speech is louder, UNDERLINED ALL CAPS  is really loud. If CHAT-CA doesn't need use this level of distinction, both variants could be search/replaced with ◉ markers.
