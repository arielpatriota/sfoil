#*********************************************************
# Makefile for XFOIL V6.996 (Ajustado para MSYS2 UCRT64 / Windows 11)
# Inclui suporte a Ícone, Copyright e Instalador Completo para o SFOIL
#*********************************************************

SHELL = sh
BINDIR = .

PROGS = sfoil pplot pxplot

SRC = ../src
OSRC = ../osrc

XFOILOBJ = xfoil.o xpanel.o xoper.o xtcam.o xgdes.o xqdes.o xmdes.o \
xsolve.o xbl.o xblsys.o xpol.o xplots.o pntops.o xgeom.o xutils.o modify.o \
blplot.o polplt.o aread.o naca.o spline.o plutil.o iopol.o gui.o sort.o \
dplot.o profil.o

PPLOTOBJ = pplot.o polplt.o sort.o iopol.o
PXPLOTOBJ = pxplot.o plutil.o gui.o

XUTILOBJ  = userio.o

# Arquivos de transicao e mapa Orr-Sommerfeld
OSOBJ = frplot.o ntcalc.o osmap.o getosfile.o

# Objeto de recursos do Windows para o SFOIL
RESOURCEOBJ = resources.o

# Aponta para a biblioteca gerada pelo 'make mingwDP' na pasta plotlib
PLTOBJ = ../plotlib/libPlt_gDP.a

# Bibliotecas do Windows para renderizacao grafica GDI32
PLTLIB = -lgdi32

### Configuração do Compilador GFortran, GCC e Windres
FC = gfortran
CC = gcc
RC = windres

# Configuração dos caminhos do WiX Toolset v3.14 instalados no Windows
WIX_CANDLE = "/c/Program Files (x86)/WiX Toolset v3.14/bin/candle.exe"
WIX_LIGHT  = "/c/Program Files (x86)/WiX Toolset v3.14/bin/light.exe"
# ADICIONADO: Variável para a ferramenta de colheita automática do WiX
WIX_HEAT   = "/c/Program Files (x86)/WiX Toolset v3.14/bin/heat.exe"

# Flags obrigatórias para evitar o bug de precisão e memória em 64-bit
CHK =

#após o code::blocks (ativar flag de segurança matemática)
#CHK = -fpe-trap=zero,overflow,invalid -fcheck=bounds
DBL = -fdefault-real-8

# após o code::blocks
FFLAGS = -O3 -march=native -fno-automatic -fallow-argument-mismatch -std=legacy $(CHK) $(DBL)
FFLOPT = -O3 -march=native -fno-automatic -fallow-argument-mismatch -std=legacy $(CHK) $(DBL)
CFLAGS = -O3 -march=native -DWIN32 -DUNDERSCORE

FTNLIB =

all: $(PROGS)

# Regra msi atualizada com a correção automática do sed
msi: sfoil pplot pxplot
	@echo "========================================="
	@echo " Coletando as DLLs de dependência do PC  "
	@echo "========================================="
	cp /ucrt64/bin/libgfortran-5.dll .
	cp /ucrt64/bin/libquadmath-0.dll .
	cp /ucrt64/bin/libgcc_s_seh-1.dll .
	@echo "========================================="
	@echo " Varrendo dinamicamente a pasta de DOCs  "
	@echo "========================================="
	# 1. O heat gera o XML bruto
	$(WIX_HEAT) dir "$(CURDIR)/$(SRC)/doc" -cg DocComponents -dr DOCSFOLDER -srd -gg -sfrag -out "$(CURDIR)/doc_generated.wxs"

	# 2. CORREÇÃO AUTOMÁTICA: O sed corrige os caminhos substituindo SourceDir pelo caminho absoluto
	sed -i 's|SourceDir|../src/doc|g' "$(CURDIR)/doc_generated.wxs"

	@echo "========================================="
	@echo " Gerando o Instalador Profissional .msi  "
	@echo "========================================="
	$(WIX_CANDLE) -ext WixUtilExtension "$(CURDIR)/$(SRC)/sfoil.wxs" "$(CURDIR)/doc_generated.wxs" -o "$(CURDIR)/"
	$(WIX_LIGHT) -ext WixUIExtension -ext WixUtilExtension "$(CURDIR)/sfoil.wixobj" "$(CURDIR)/doc_generated.wixobj" -o "$(CURDIR)/sfoil_installer.msi"
	@echo "========================================="
	@echo " Instalador criado com sucesso na pasta! "
	@echo "========================================="

clean:
	-/bin/rm -f $(PROGS) $(PROGS:=.exe) *.o *.wixobj *.msi doc_generated.* libgfortran-5.dll libquadmath-0.dll libgcc_s_seh-1.dll

sfoil: $(XFOILOBJ) $(XUTILOBJ) $(OSOBJ) $(RESOURCEOBJ)
	$(FC) -o sfoil $(XFOILOBJ) $(XUTILOBJ) $(OSOBJ) $(RESOURCEOBJ) $(PLTOBJ) $(PLTLIB) $(FTNLIB)

pxplot: $(PXPLOTOBJ) $(XUTILOBJ)
	$(FC) -o pxplot $(PXPLOTOBJ) $(XUTILOBJ) $(PLTOBJ) $(PLTLIB) $(FTNLIB)

pplot: $(PPLOTOBJ) $(XUTILOBJ)
	$(FC) -o pplot $(PPLOTOBJ) $(XUTILOBJ) $(PLTOBJ) $(PLTLIB) $(FTNLIB)

blu: blu.o profil.o
	$(FC) -o blu blu.o profil.o

# Regra para compilação do arquivo de recursos .rc para objeto .o
resources.o: $(SRC)/resources.rc
	$(RC) -i $(SRC)/resources.rc -o resources.o

blu.o: $(SRC)/blu.f
	$(FC) -c $(FFLAGS) $(SRC)/blu.f

xfoil.o: $(SRC)/xfoil.f $(SRC)/XFOIL.INC $(SRC)/XBL.INC
	$(FC) -c $(FFLAGS) $(SRC)/xfoil.f
xpanel.o: $(SRC)/xpanel.f $(SRC)/XFOIL.INC
	$(FC) -c $(FFLOPT) $(SRC)/xpanel.f
xoper.o: $(SRC)/xoper.f $(SRC)/XFOIL.INC $(SRC)/BLPAR.INC
	$(FC) -c $(FFLAGS) $(SRC)/xoper.f
xsolve.o: $(SRC)/xsolve.f $(SRC)/XFOIL.INC
	$(FC) -c $(FFLOPT) $(SRC)/xsolve.f
dplot.o: $(SRC)/dplot.f $(SRC)/XFOIL.INC
	$(FC) -c $(FFLOPT) $(SRC)/dplot.f
xtcam.o: $(SRC)/xtcam.f $(SRC)/XFOIL.INC $(SRC)/XDES.INC
	$(FC) -c $(FFLAGS) $(SRC)/xtcam.f
xgdes.o: $(SRC)/xgdes.f $(SRC)/XFOIL.INC $(SRC)/XDES.INC
	$(FC) -c $(FFLAGS) $(SRC)/xgdes.f
xqdes.o: $(SRC)/xqdes.f $(SRC)/XFOIL.INC $(SRC)/XDES.INC
	$(FC) -c $(FFLAGS) $(SRC)/xqdes.f
xmdes.o: $(SRC)/xmdes.f $(SRC)/XFOIL.INC $(SRC)/XDES.INC $(SRC)/CIRCLE.INC
	$(FC) -c $(FFLAGS) $(SRC)/xmdes.f
xbl.o: $(SRC)/xbl.f $(SRC)/XFOIL.INC $(SRC)/XBL.INC $(SRC)/BLPAR.INC
	$(FC) -c $(FFLAGS) $(SRC)/xbl.f
xblsys.o: $(SRC)/xblsys.f $(SRC)/XBL.INC $(SRC)/BLPAR.INC
	$(FC) -c $(FFLAGS) $(SRC)/xblsys.f
xplots.o: $(SRC)/xplots.f $(SRC)/XFOIL.INC $(SRC)/XDES.INC
	$(FC) -c $(FFLAGS) $(SRC)/xplots.f
pntops.o: $(SRC)/pntops.f $(SRC)/XFOIL.INC $(SRC)/XDES.INC
	$(FC) -c $(FFLAGS) $(SRC)/pntops.f
blplot.o: $(SRC)/blplot.f $(SRC)/XFOIL.INC $(SRC)/BLPAR.INC
	$(FC) -c $(FFLAGS) $(SRC)/blplot.f
xpol.o: $(SRC)/xpol.f $(SRC)/XFOIL.INC $(SRC)/PINDEX.INC
	$(FC) -c $(FFLAGS) $(SRC)/xpol.f
xgeom.o: $(SRC)/xgeom.f
	$(FC) -c $(FFLAGS) $(SRC)/xgeom.f
xutils.o: $(SRC)/xutils.f
	$(FC) -c $(FFLAGS) $(SRC)/xutils.f
modify.o: $(SRC)/modify.f
	$(FC) -c $(FFLAGS) $(SRC)/modify.f
aread.o: $(SRC)/aread.f
	$(FC) -c $(FFLAGS) $(SRC)/aread.f
naca.o: $(SRC)/naca.f
	$(FC) -c $(FFLAGS) $(SRC)/naca.f
plutil.o: $(SRC)/plutil.f
	$(FC) -c $(FFLAGS) $(SRC)/plutil.f
userio.o: $(SRC)/userio.f
	$(FC) -c $(FFLAGS) $(SRC)/userio.f
gui.o: $(SRC)/gui.f
	$(FC) -c $(FFLAGS) $(SRC)/gui.f
spline.o: $(SRC)/spline.f
	$(FC) -c $(FFLAGS) $(SRC)/spline.f
sort.o: $(SRC)/sort.f
	$(FC) -c $(FFLAGS) $(SRC)/sort.f
profil.o: $(SRC)/profil.f
	$(FC) -c $(FFLAGS) $(SRC)/profil.f

polplt.o: $(SRC)/polplt.f $(SRC)/PINDEX.INC
	$(FC) -c $(FFLAGS) $(SRC)/polplt.f
iopol.o: $(SRC)/iopol.f $(SRC)/PINDEX.INC
	$(FC) -c $(FFLAGS) $(SRC)/iopol.f

pplot.o: $(SRC)/pplot.f $(SRC)/PPLOT.INC $(SRC)/PINDEX.INC
	$(FC) -c $(FFLAGS) $(SRC)/pplot.f
pxplot.o: $(SRC)/pxplot.f $(SRC)/PXPLOT.INC
	$(FC) -c $(FFLAGS) $(SRC)/pxplot.f

frplot0.o: $(SRC)/frplot0.f
	$(FC) -c $(FFLAGS) $(SRC)/frplot0.f
frplot.o: $(SRC)/frplot.f
	$(FC) -c $(FFLAGS) $(SRC)/frplot.f
ntcalc.o: $(SRC)/ntcalc.f
	$(FC) -c $(FFLAGS) $(SRC)/ntcalc.f

osmap.o: $(OSRC)/osmap.f
	$(FC) -c $(FFLAGS) $(OSRC)/osmap.f

getosfile.o: $(OSRC)/getosfile.c
	$(CC) -c $(CFLAGS) $(OSRC)/getosfile.c
