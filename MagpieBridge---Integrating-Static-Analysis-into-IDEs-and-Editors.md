MagpieBridge - integrates static analyses into IDEs and editors. 
Normal complexities for integration is m x n and Magpie Bridge will reduce this to m + n complexity. 
Uses Language Server Protocol to integrate program analysis into preferred editor and IDE. 
** Wala analysis is used for creating the instruction register on which to perform the analysis. Accuracy of Wala analysis (python vs Java) will not directly effect this process. 
Other features: LSP offers UI features as a more advanced analysis tool. 

As we work with WALA and CodeNet source code: we have to construct it to build nicely with MagpieBridge so that we can convert it over to various IDEs (currently working on IntelliJ)

https://www.bodden.de/pubs/ldb19magpiebridge.pdf