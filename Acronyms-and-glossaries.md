Read about the [glossaries package](http://ctan.math.washington.edu/tex-archive/macros/latex/contrib/glossaries/glossariesbegin.pdf). 

# Example (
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
