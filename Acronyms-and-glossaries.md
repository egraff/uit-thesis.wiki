Read about the [glossaries package](http://ctan.math.washington.edu/tex-archive/macros/latex/contrib/glossaries/glossariesbegin.pdf). 

# Example
In your preample add `\makeglossaries` and your acronyms, and `\printacronyms` in the frontmatter: 

```
\documentclass[USenglish]{uit-thesis}
...
\makeglossaries
\newacronym{ftp}{FTP}{File Transfer Protocol}
% or load from file: \loadglsentries{acronyms}
...
...
\begin{document}
...
\frontmatter
\printacronyms
...
\mainmatter
...
```

Remember that you also need to run the `makeglossaries` command (or a similar index command, such as xindy) as part of your LaTeX build rules to be able to produce the List of Abbreviations. Alternatively, you can add the following at the top of your main LaTeX file:

```
\immediate\write18{makeglossaries -q "\jobname"}
```

For this to work, however, you need to make sure you run `pdflatex` with the `-shell-escape` (sometimes known as `-enable-write18`) flag. 
