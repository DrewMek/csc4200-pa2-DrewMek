# AI Use Disclosure — PA2

_Generative AI is allowed on PA2 as a tutor, reviewer, debugging partner and
helper with tooling. It is not allowed to be the author of your work. See the PA2
brief, "AI, Authorship and You". Fill in every section. "None" is an acceptable
answer only if it is true._

## 1. Did you use generative AI on this assignment?

- [ ] No. None of us used any generative AI tool for any part of PA2.
- [0] Yes, as described below.

## 2. Statement (the syllabus form)

> The author acknowledges the utilization of _Claude Opus 5.5_, a language model
> developed by Anthropic, in the preparation of this assignment. Claude Opus
> was employed in the following manner(s) within this assignment:
> Explaining all relevant concepts for this assignment, reviewing all code, debugging most bugs, 
> suggesting how to test code and helping to write that test code.

## 3. Log

_One row per substantive interaction, by any team member. Summaries are fine; you do not need to paste
whole conversations, but keep them in case you are asked._

| # | What I asked (summary)                                                                                    | What I used from the answer                                                       | What I changed or rejected                                                                    | How I checked it was right                                         |
|---|-----------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| 1 | How would you simply describe [thing], and what parts are truly important to understand for this project? | I had it make analogies for what TCP is in a way thats easy to understand for me. | Nothing, this was info gathering                                                              | I had it give me the sources it pulled from, if any.               |
| 2 | I am unfamiliar with how this tool works, can you give me a guided tour?                                  | Learned how to write and use important tools                                      | Sometimes it wasn't completely accurate.  I went to official docs for more than a few things. | Checked official docs when things did not match up or smell right. |
 | 3 | I am having a stubborn issue here.  Do you spot anything wrong with my logic, or did I miss something?   | It tries to be as careful as possible in accordance with the ai_use statements, but usually it had good advice that puts me on the right line of thinking. Usually.  I might have referenced a bug with indentation a time or two by now.  I checked correctness by running make check, and if it didn't work then I used my brain until I got stuck again.


## 4. Where AI-produced material remains

_List each file and function (or document section) that still contains code or
text an AI tool generated, even after you edited it. If none, say none._

None.  I never had AI generate text or a function for me to directly copy or paste.  I did use it for cases of syntax confusion.  I don't even think it would let me.
Again, I used AI liberally in every other way.  
If this means I should declare parts where AI shaped HOW I made something, then I will say everywhere.  
I basically used it for a lot of strong detailed advice.


## 5. One thing the AI got wrong — or how you checked it

_Describe one answer, suggestion or piece of code that was wrong, misleading or
did not fit the specification, and how you caught it. If you found nothing wrong,
say so and describe how you checked (a test you ran, the part of the
specification you compared it with). If you did not use AI, describe one thing
you got wrong yourself and how you caught it._

The ai advice I followed in writing the code and designing the architecture was 99% accurate and only had one real bug story to speak of.
Test S01 failed, with my etpt_send function failing, saying KeyError 258.  The trace showed that the error was in
or around our RTT sample line, and with some ai assistance it was clear that conn.unacked[ack] needed to be
conn.unacked[ack-1] instead. S01 then passed, because the out of bounds crash was fixed.
