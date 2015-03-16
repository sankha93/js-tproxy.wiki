The detailed instructions for building SpiderMonkey is present on the [SpiderMonkey - Build Documentation](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey/Build_Documentation) MDN page.

Specific instructions to build the two different implementations for the transparent proxies are below.

## isTransparent Trap

The source tree for the isTransparent trap can be found in the [isTransparent-trap](https://github.com/sankha93/js-tproxy/tree/isTransparent-trap) branch of the repository.

To build the repository use the following commands:

```
cd js/src
autoconf-2.13
mkdir build_OPT.OBJ
cd build_OPT.OBJ
../configure --disable-gcgenerational
# Use "mozmake" on Windows
make
```

To enable the logging of proxy comparision operations use the flag `--enable-logging` in the configure step.

## TransparentProxy

The source tree for the TransparentProxy trap can be found in the [global-tproxy-object](https://github.com/sankha93/js-tproxy/tree/global-tproxy-object) branch of the repository.

To build the repository use the following commands:

```
cd js/src
autoconf-2.13
mkdir build_OPT.OBJ
cd build_OPT.OBJ
../configure --disable-gcgenerational
# Use "mozmake" on Windows
make
```
