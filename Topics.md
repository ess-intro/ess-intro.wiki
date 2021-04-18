## Topics

### In "Production" and live (see [front page](https://ess-intro.github.io))

- [First Steps with Emacs](https://github.com/ess-intro/presentation-first-steps) by @eddelbuettel. ~Possible reviewer(s): TBD~
- [ESS Installation](https://github.com/ess-intro/presentation-ess-base-install) by @plantarum.  ~Possible reviewer(s): TBD~ 
- [ESS with Spacemacs](https://github.com/ess-intro/presentation-ess-from-spacemacs) by @aezarebski. ~Possible reviewer(s): TBD~ 
- [Customizing and Extending](https://github.com/ess-intro/presentation-ess-customization/) by @frederic-santos. Reviewer(s): @plantarum 
- [ESS and Org-Mode](https://github.com/ess-intro/presentation-org-mode) by @greg-minshall.  Reviewer(s): @frederic-santos  

### In Preparation

The following list tries to order the presentations from 'general' ("intro") to more 'specific' (and the order is by no means final).

- [ESS and RMarkdown](https://github.com/ess-intro/presentation-rmarkdown) by @plantarum.  Possible reviewer(s): TBD 
- [ESS with Remote Servers](https://github.com/ess-intro/presentation-remote-server) by @chr1swallace. Possible reviewer(s): TBD 

### Needed

This is a subset of possible topics from below. Please 'adopt' a topic and add it.  It can be moved up as progress is made.

- any interest in Emacs daemon + client mode ? I (@eddelbuettel) use it a ton and could demo that.  
  Stateful sessions are really nice for multiple (quasi-persistent) ESS sessions too
- how about Emacs in terminal mode in tmux / byobu and with that showing a shared session ? There is currently so
  much social media hoopla over 'paired programming in vs code' which ... a smart GSoC student showed probably 15 years or
  so ago via tmux.
- simple video about `C-x c` and compile mode invoking `make -k` by default which is suitable for just about any command (_i.e._ (R)Markdown render, script run, package build, ...)
- ... add more items here as ideas pop up ...



### Old Content Below

(The initial list is from our [initial collabedit page](http://collabedit.com/537yq) and copied over 2021-01-02 15:14 CST.)

1. installing ESS (possibly special mention to the bundles by VG for Windows
   - and macOS, or KH for social science, or ...) -- no difficulty installing 
1. maybe different Emacs frontends and ESS?  Spacemacs, Doom, ...  Does anybody here use one of them and could show the use? 
   - (SB: I don't) 
   - [AZ: If a spacemacs user is needed I could put together a couple of slides] [CW: if AZ puts spacemacs together, I could provide parallel version for doom]
1. basic editing, highlighting etc maybe up to easily running multiple
   - buffers and renaming them, auto*magic* indentation and color highlighting etc pp. 
   - Working with sexp (C-M-f C-M-b C-M-k)
   - C-x n d (narrow to defun) useful for code renaming in re-factoring functions.
1. basic selection and running of code: line, region, function, buffer (without getting lost in too long an Emacs sermon -- this may be a 5 min topic)
1. invoking help (on functions, objects, ...), running examples from help
1. additional customization for ESS: auto-completion with company / company-quickhelp, syntax checking with Flycheck, configuring buffer display, Rdired, etc. [FS]
1. other relevant Emacs tricks ?
   - SB: getting electric pair to work properly? I have never succeeded in that and disabled it. 
   - also see suggestions on i) org-mode ii) magit
1. ESS and RMarkdown, polymode [TS] examples / demos
   - ESS and Rnw too (CR)
1. package building with ESS (can share my workflow [AD])
   - (Suggestion: simple demo, five mins are filled easily and quickly. Deeper comparisons to alternative approaches may best be left for another day)
1. package documentation with roxygen2 via ESS (part of package building ? [AD])
1. debugging with ESS
1. git via magit (magit is supercool, but is there sth. special about ESS/magit? DS)
1. other Emacs voodoo like tramp use with ESS ? [CW: I could try and show this]
1. object browsers, Rdired, ... 
1. your most favourite trick here!
1. your second most favourite trick here too!
1. Auto-formatting code
   - does this already exist in ESS? 
   - (DE: I say it exists and is a basic topic for above yes, see https://cran.r-project.org/doc/manuals/r-release/R-ints.html#R-coding-standards)
1. blogging with Emacs, RMarkdown, Blogdown, Hugo, ESS, ... 
   - (DE: This needs focus, at present it is entire second series of talks beyond this one)
   - (TS: I agree this is too much to cover comprehensively. I do think there could be value in demonstrating how blogging works with these tools. The objective would be to show what is possible, and how easy it is to use. That might motivate the audience to look into how to do it, or lead to a follow up series with detailed instruction on the different components)
   - (DE: Not to dampen your energy and enthusiasm but that "give a teaser and hope people study more" is true of every topic and lecture, in essence.  And why we want a "5 minute limit".)
   - (GM: i do think that, for someone coming from the outside, seeing someone with a seamless flow generating a data-, graph-full blog page might well convince them to think, "oh, you can do *that*, that easily?  let's look some more".  but, maybe just as a teaser, not so much instructional?)
   - (DE: Sure. I just do not think you can do it well enough in five mins given all the details. Happy to be proven wrong :) )
1. ESS and org mode [GM]
   - life in an ESS Org Src buffer (GM)
1. Possible duplicate of point 2) ESS and Emacs for VI users ?  Anybody use Vile or Spacemacs?  
