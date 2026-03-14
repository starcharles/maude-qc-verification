LATEXMK ?= latexmk
PDFTOPS ?= pdftops
PYTHON ?= python
MOD_EXP_TEX ?= mod-exp/mod-exp.tex

# Recursively collect all .tex files under docs/circuits.
rwildcard = $(foreach d,$(wildcard $(1)/*),$(call rwildcard,$(d),$(2)) $(filter $(subst *,%,$(2)),$(d)))

TEX_FILES := $(call rwildcard,.,*.tex)
PDF_FILES := $(TEX_FILES:.tex=.pdf)
EPS_FILES := $(TEX_FILES:.tex=.eps)

.PHONY: all pdf eps clean clean-all mod-exp-tex mod-exp-format mod-exp-regen

all: pdf eps

pdf: $(PDF_FILES)

eps: $(EPS_FILES)

mod-exp-tex:
	$(PYTHON) "../../qiskit/src/quantum_circuits/mod/mod_exp/visualizer.py" > "$(MOD_EXP_TEX)"

mod-exp-format:
	$(PYTHON) -c 'from pathlib import Path; import re; p=Path("$(MOD_EXP_TEX)"); t=p.read_text(); i=t.find(r"\documentclass"); t=t[i:] if i!=-1 else t; to=lambda s:r"\mathbf{"+re.sub(r"^\\(?:mathrm|mathbf)\{(.*)\}$$", r"\1", s.strip())+"}"; proc=lambda ln: re.sub(r"(\\(?:nghost|lstick)\{\{)([^{}]+?)(\}\s*:\s*\})", lambda m:m.group(1)+to(m.group(2))+m.group(3), ln); lines=[proc(ln) for ln in t.splitlines()]; p.write_text("\n".join(lines)+"\n")'

mod-exp-regen: mod-exp-tex mod-exp-format

%.pdf: %.tex
	$(LATEXMK) -pdf -interaction=nonstopmode -halt-on-error "$<"

%.eps: %.pdf
	$(PDFTOPS) -eps "$<" "$@"

clean:
	$(LATEXMK) -C $(TEX_FILES)
	rm -f $(EPS_FILES)

clean-all: clean
	rm -f $(PDF_FILES)
