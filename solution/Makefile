CFLAGS = -wall -Wextra

all:
	helloworld

helloworld: helloworld.c

check: 
	cpplint helloworld.c

test: helloworld
	./test.sh

clean:
	-rm -f helloworld
	-rm -f *~
