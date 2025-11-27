.PHONY: build clean view

build:
	pdflatex -interaction=nonstopmode cv.tex
	pdflatex -interaction=nonstopmode cv.tex

clean:
	rm -f cv.pdf cv.aux cv.log cv.out

view: build
	open cv.pdf

