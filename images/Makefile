.POSIX:
.DELETE_ON_ERROR:

.PHONY: all
all: OpenCOMAL.pdf

OpenCOMAL.pdf: OpenCOMAL.tex
	context $^

OpenCOMAL.tex: head.tex ../OpenCOMAL.md
	cp head.tex OpenCOMAL.tmp
	pandoc -f gfm -t context ../OpenCOMAL.md >> OpenCOMAL.tmp
	mv OpenCOMAL.tmp $@
