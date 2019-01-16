PDFS = bibtest.pdf

all:  $(PDFS)

$(PDFS): force

%.pdf:  %.tex
	latexmk -pdf $<

clean:
	$(RM)  *.log *.aux \
        *.cfg *.glo *.idx *.toc \
        *.ilg *.ind *.out *.lof \
        *.lot *.bbl *.blg *.gls *.cut *.hd \
        *.fls *.fdb_latexmk \
        *.dvi *.ps *.thm *.tgz *.zip *.rpi \
        *-eps-converted-to.pdf \
        $(PDFS) 

.PHONY: force

