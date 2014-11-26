_Disclaimer: This by no means provide a way of building xhp for production environment. Performance is poor and you should use it for testing only._

### Building XHP 1.4 for PHP 5.5

Requirements:

* PHP5.5 source
* Visual Studio 2012 (Express version is Okay)
* A Linux machine/VM

Instructions:

* Follow [PHP step by step build for Windows](https://wiki.php.net/internals/windows/stepbystepbuild) to compile PHP 5.5. If you are compiling it for FPM, choose non-thread safe in `configure` parameters.

Suppose your PHP source directory is `C:\php-sdk\phpdev\vc11\x86\phpsrc\`, there should be new directories created namely `C:\php-sdk\phpdev\vc11\x86\phpsrc\Release\php-5.5.XX-devel-VC11-x86\lib` and `C:\php-sdk\phpdev\vc11\x86\phpsrc\Release\php-5.5.XX-devel-VC11-x86\include`, housing the library and included files respectively. XX is the minor version of PHP.

* In Visual Studio, create a new Win32 DLL project, set up the project as stated in [this article](http://blog.slickedit.com/2007/09/creating-a-php-5-extension-with-visual-c-2005/).

Some of the instructions are obsolete. In particular, VC++ does not support preprocessor directives such as `ZEND_DEBUG=0` anymore. We need a workaround described in later part of this article.

Add all XHP source and header files to the project. Some files will be missing since they are automatically generated using tools such as `re2c` and `bison`, both of which are missing on the Windows system. You need a Linux machine to generate those files. Alternatively, you can download the generated files from [this fork](https://github.com/tengyifei/xhp/tree/master/xhp).

The generated files are:
```
xhp/fastpath.cpp
xhp/parser.yacc.cpp
xhp/parser.yacc.hpp
xhp/scanner.lex.cpp
xhp/scanner.lex.hpp
```