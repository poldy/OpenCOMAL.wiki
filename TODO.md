Basically, too much to start documenting here.... :-)

But, what about:

- [ ] ~Remove internal reliance on chr$(0) as end-of-string~
- [x] A Windowing interface
- [x] We could do with some comments in the source tree... :-)
- [ ] A better SAVEd file format that can withstand some changes in the internal format (XDR?)
- [ ] ~A rewrite in C++ (has been long on my mind)~
- [ ] Finish internationalisation of messages
- [x] Fix the dependencies in the Makefile
- [ ] Heavily recursive Comal programs mess up the interpreter a bit. Maybe it's a good idea to rewrite a bit of the cental interpreter to not recurse into itself too much. Or keep track of the stack size and pose a limit on the heap size the interpreter can allocate.
- [ ] Pass some more of the Common COMAL test suite, if it makes sense
- [ ] Support more of the "STANDARD" module
- [x] Migrate most docs to a Wiki?
