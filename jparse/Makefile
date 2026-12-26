ifndef OBJLIB
$(error OBJLIB is not set. Usage: make OBJLIB=<library> SRCDIR=<directory>)
endif

ifndef SRCDIR
$(error SRCDIR is not set. Usage: make OBJLIB=<library> SRCDIR=<directory>)
endif

SHELL := /QOpenSys/pkgs/bin/bash

.PHONY: all jparsei

all: jparsei

jparsei:
	cl "CRTSQLCBLI OBJ($(OBJLIB)/JPARSEI) SRCSTMF('$(SRCDIR)/jparsei.sqlcblle') OPTION(*APOST) CVTCCSID(*JOB)"
