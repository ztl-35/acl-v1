# ACL Survey Paper Makefile
# Usage:
#   make          - Build paper (PDFLaTeX)
#   make view     - Build and open PDF
#   make clean    - Remove temporary files
#   make distclean - Remove all generated files

.PHONY: all view clean distclean

TEX = pdflatex
BIB = bibtex
MAIN = main
OUTPUT = ACL27-survey-paper

all: $(OUTPUT).pdf

$(OUTPUT).pdf: $(MAIN).tex sections/*.tex bib/*.bib appendix/*.tex acl.sty
	$(TEX) -jobname=$(OUTPUT) $(MAIN)
	$(BIB) $(OUTPUT)
	$(TEX) -jobname=$(OUTPUT) $(MAIN)
	$(TEX) -jobname=$(OUTPUT) $(MAIN)
	@echo "============================================"
	@echo "Build complete: $(OUTPUT).pdf"
	@echo "============================================"

$(MAIN).pdf: $(MAIN).tex
	$(TEX) $(MAIN)
	$(BIB) $(MAIN)
	$(TEX) $(MAIN)
	$(TEX) $(MAIN)

quick:
	$(TEX) -jobname=$(OUTPUT) $(MAIN)

view: $(OUTPUT).pdf
	open $(OUTPUT).pdf

clean:
	rm -f *.aux *.log *.out *.bbl *.blg *.toc *.lof *.lot *.fls *.fdb_latexmk
	rm -f $(MAIN).pdf $(OUTPUT).pdf

distclean: clean
	rm -f $(MAIN).pdf $(OUTPUT).pdf

# For overleaf / online export
archive:
	cd .. && tar czf draft.tar.gz draft/
