ifndef OBJLIB
$(error OBJLIB is not set. Usage: make OBJLIB=<library> SRCDIR=<directory>)
endif

ifndef SRCDIR
$(error SRCDIR is not set. Usage: make OBJLIB=<library> SRCDIR=<directory>)
endif

SHELL := /QOpenSys/pkgs/bin/bash

.PHONY: all srchall srchodo tblcmp

all: srchall srchodo tblcmp

srchall:
	cl "CRTBNDCBL PGM($(OBJLIB)/SRCHALL) SRCSTMF('$(SRCDIR)/srchall.cblle') TGTCCSID(*JOB) OPTION(*APOST)"

srchodo:
	cl "CRTBNDCBL PGM($(OBJLIB)/SRCHODO) SRCSTMF('$(SRCDIR)/srchodo.cblle') TGTCCSID(*JOB) OPTION(*APOST)"

tblcmp:
	cl "CRTBNDCBL PGM($(OBJLIB)/TBLCMP) SRCSTMF('$(SRCDIR)/tblcmp.cblle') TGTCCSID(*JOB) OPTION(*APOST)"
