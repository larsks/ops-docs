D2FILES = $(wildcard *.d2)
SVGFILES = $(D2FILES:.d2=.svg)

%.svg: %.d2
	d2 $< $@

%.png: %.d2
	d2 %< $@

all: $(SVGFILES)
