# compiler definition
CC = aarch64-linux-gnu-gcc

# compiler flags
CFLAGS = -Wall -Wextra -O2

# linker flags
LDFLAGS = -L$(BUILDDIR) -lmessage -Wl,-rpath,'$$ORIGIN'

# build directory
BUILDDIR = build

# targets
TARGET = $(BUILDDIR)/hello
LIBRARY = $(BUILDDIR)/libmessage.so

.PHONY: all clean

all: $(BUILDDIR) $(LIBRARY) $(TARGET)

# create the build directory if it does not exist
$(BUILDDIR):
	mkdir -p $@

# build the shared library
$(LIBRARY): message.c message.h
	$(CC) $(CFLAGS) -fPIC -shared -o $@ message.c


# build the executable
$(TARGET): main.c message.h $(LIBRARY)
	$(CC) $(CFLAGS) -o $@ main.c $(LDFLAGS)

# clean generated files
clean:
	rm -f $(TARGET) $(LIBRARY)
	rmdir $(BUILDDIR)
