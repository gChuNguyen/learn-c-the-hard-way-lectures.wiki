BSD make

pkgsrc


***
``````
# These are the usual CFLAGS that you set in all of your project, along with a few others that may be needed to build library. You may need to adjust these for different platforms. 
CFLAGS=-g -O2 -Wall -Wextra -Isrc -rdynamic -DNDEBUG $(OPTFLAGS)
LIBS=-ldl $(OPTLIBS)
PREFIX?=/usr/local

SOURCES=$(wildcard src/**/*.c src/*.c)
OBJECTS=$(patsubst %.c,%.o,$(SOURCES))

TEST_SRC=$(wildcard tests/*_tests.c)
TESTS=$(patsubst %.c,%,$(TEST_SRC))

TARGET=build/libYOUR_LIBRARY.a
SO_TARGET=$(patsubst %.a,%.so,$(TARGET))

# The Target Build
all: $(TARGET) $(SO_TARGET) tests

dev: CFLAGS=-g -Wall -Isrc -Wall -Wextra $(OPTFLAGS)
dev: all

// Repeat a target here
$(TARGET): CFLAGS += -fPIC // Change variable target set
$(TARGET): build $(OBJECTS) // This target depends on these build and OBJECT files
	ar rcs $@ $(OBJECTS)
	ranlib $@ //$@ means the target whatever the current target is. It's a placeholder for whatever this is

// This target i don't really need to set this FPIC option
$(SO_TARGET): $(TARGET) $(OBJECTS)
	$(CC) -shared -o $@ $(OBJECTS)

build:
	@mkdir -p build
	@mkdir -p bin

# The Unit Tests
.PHONY: tests
tests: CFLAGS += $(TARGET)
tests: $(TESTS)
	sh ./tests/runtests.sh

# The Cleaner
clean:
	rm -rf build $(OBJECTS) $(TESTS)
	rm -f tests/tests.log 
	find . -name "*.gc*" -exec rm {} \;
	rm -rf `find . -name "*.dSYM" -print`

# The Install
install: all 
	install -d $(DESTDIR)/$(PREFIX)/lib/
	install $(TARGET) $(DESTDIR)/$(PREFIX)/lib/

# The Checker
# This is a handy way to find all the bad functions. So just runs a program called **egrep**to do a big regex search on your code and spit out any functions that are suspect
check:
	@echo Files with potentially dangerous functions.
	@egrep '[^_.>a-zA-Z0-9](str(n?cpy|n?cat|xfrm|n?dup|str|pbrk|tok|_)\
		|stpn?cpy|a?sn?printf|byte_)' $(SOURCES) || true
``````

## Breakdown
> Remember that you need to consistently indent the ***Makefile*** with tab characters. Your text editor should know that and do the right thing. If it doesn't use a different text editor.
### The Header
This Makefile is designed to build a library reliably on almost any platform using special features of ***GNU make***. We'll be working on this library later, so break down each part in sections, starting with the header.
