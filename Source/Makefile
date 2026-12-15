CC      = g++
Options = -std=c++20 -Wall -fexceptions -O2 -mwindows
#-------------------------------------------------------------------------------

Includes = -I../Source \
           -IControls  \
           -ITools \
           -IResources

Libraries  = -ltoolbox -lgdi32 -luser32 -lkernel32 -lcomctl32
LibInclude = -LTools/lib
LibArchive = Tools/lib/libtoolbox.a
#-------------------------------------------------------------------------------

Version = -DMAJOR_VERSION=1 -DMINOR_VERSION=13

Objects += obj/Global.o
Objects += obj/Controls/ComboBox.o
Objects += obj/Controls/Control.o
Objects += obj/Controls/Label.o
Objects += obj/Controls/Menu.o
Objects += obj/Controls/TextBox.o
Objects += obj/Resources/Resources.res

Headers += *.h
Headers += Controls/*.h
Headers += Tools/toolbox/*.h
Headers += Resources/*.h
#-------------------------------------------------------------------------------

.PHONY: clean all FORCE
.SECONDARY:

all: bin/EngCalc.exe

clean:
	rm -rf bin
	rm -rf obj
	$(MAKE) -C Tools clean
#-------------------------------------------------------------------------------

# Binaries

bin/EngCalc.exe: main.cpp $(LibArchive) $(Objects) $(Headers)
	mkdir -p bin
	$(CC) $(Options) $(Version) $(Includes) $< $(Objects) -s $(LibInclude) $(Libraries) -o $@
#-------------------------------------------------------------------------------

# Objects

obj/%.o: %.cpp $(Headers)
	mkdir -p $(@D)
	$(CC) $(Options) $(Version) $(Defines) -c $(Includes) $< -o $@

Tools/lib/libtoolbox.a: FORCE
	$(MAKE) -C Tools
#-------------------------------------------------------------------------------

# Resources

obj/%.res: %.rc
	mkdir -p $(@D)
	windres.exe  -J rc -O coff -i $< -o $@
#-------------------------------------------------------------------------------

