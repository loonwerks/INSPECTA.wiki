The SysMLv2 Reference Implementation working group implemented a SysMLv2 plugin for Eclipse.  It is terribly inefficient, but does provide a nice text editor with common IDE features, and also supports a graphical environment via GraphViz.  The implementation is open source and available on Github here: https://github.com/Systems-Modeling/SysML-v2-Release.  They also include some documentation in the repo that was very helpful for me to learn the basics of the language.  Specifically, the [Intro to the SysML v2 Language-Textual Notation](https://github.com/Systems-Modeling/SysML-v2-Release/blob/master/doc/Intro%20to%20the%20SysML%20v2%20Language-Textual%20Notation.pdf).

There’s also an open source implementation available for VS Code called SysIde that’s developed by Sysmetry.  They actually have two identical-looking repos, one on Github and the other on Gitlab.  I didn’t bother looking into why they do this, but here’s the Github location (which includes a link to the Gitlab repo): https://github.com/sensmetry/sysml-2ls.

Langium is a DSL tool for VS Code that is based on XText.  Langium even has a translator that somewhat accurately translates an XText grammar to a Langium grammar.  Langium’s website is here: https://langium.org/

There are some fundamental differences between how Eclipse plugins and VS Code extensions are implemented.  I’m still learning and don’t yet have a good understanding of all of them.  VS Code and Langium support the Language Server Protocol, which affects how common IDE features (syntax highlighting, scoping, validation, etc.) are implemented.  From Ben’s work this past summer it looks like accessing a SysMLv2 AST via SysIde is not the same as accessing an AADL AST in OSATE.

TypeScript is the recommended language for application programming in VS Code.  Still looking for good tutorials, but browsing https://www.typescriptlang.org/ looks like there’s some good documentation and tutorials there.

Finally, Ben did a lot of good exploratory work this past summer.  He pushed his work to a few loonwerks repos, which include forks of AADL and SysIde repos that he made experimental changes to.  He included documentation on how to use them.

As part of the effort to develop an AADL base class for SysMLv2 (so that we can specify models in SysMLv2 using AADL constructs) SEI created an AADL <-> SysMLv2 translator.  The translator is not complete and has issues translating a few things (like data types), but it’s better than nothing.  It also doesn’t translate annexes.  Ben modified the tool to insert AADL annexes as SysMLv2 “language” comments, and makes all data type Integer by default.  His modified translator, along with the AADL base class in SysMLv2 is here: https://github.com/loonwerks/aadl-sysmlv2-annex.

To run AGREE from within VS Code, Ben wrote a small extension.  The source for that is here: https://github.com/loonwerks/INSPECTA/tree/main/sysmlv2-agree

For his demo that can run AGREE from SysIde, he needed to make a few modifications to SysIde.  The forked repo is here: https://github.com/loonwerks/syside-for-agree.