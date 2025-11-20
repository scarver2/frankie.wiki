I debated with myself about the structure of this project. So many boilerplate repositories follow two delivery models.

1) Deliver a completely finished out, heavily-laden architecture, with feature-rich files for every batteries-included scenario. The end result is many files and lines of source code that a developer has to drudge through, cherrypicking relevant bits, and the recreating a new slimmed-down version. This requires a developer to become fully-immersed in the entire codebase and likely some time just to debug obscure references and syntax errors.
2) Make a bunch of folders, each with a specific feature or variation of the same application, then give each folder a name that describes the difference. A developer can rapidly identify which folder contains the code base. However, with this categorization method, it requires a developer to search each folder for differences within the code. This approach can also be difficult to maintain symmetry. It can also be difficult to recognize if enhancements to a repository affect the specific folder in use. Cloning this type of repo, downloads the entire codebase.

Enter Git's branches. 

Frankie has three major implementations of Sinatra demonstrated: rudimentary, basic, and advanced. Each major implementation has subsequent branches of some minor implementation changes and/or leverages a different Ruby Gem, technology, or programming approach. The end result is the developer can ```git pull <branch_name>``` and have a completely working code base without any extraneous cruft.

Another advantage of using branches is concise documentation. Each branch contains it's own USAGE and README specific to that codebase.

Maintaining the branches is also much easier. Any changes to the master feature branches can be easily merged into child branches without loss of integrity. A user of this repo can merge changes into personal codebases with minimal collisions that can be resolved quickly.

I hope you find this paradigm useful to rapidly develop your own Sinatra applications.

