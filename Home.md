HEY THERE! Welcome to the `extension-create` wiki page.

### Motivation

After I started writing [The Browser Extension Book](https://github.com/cezaraugusto/browser-extensions-book), I realized how much information I needed to explain that missed the point. Having to educate the audience about cross-browser compatibility, or the tooling needed to make it work, makes web extension development seem boring, complex and discourages further studies. 

Not to mention the cross-browser differences, extensions are located in a unique context where everything seems harder and tasks considered trivial in the web dev world can be surprisingly hard in the web extension context. Like, how to hot-reload a web extension? How to debug a web extension?

### Goal

I want to have the same experience I have developing cross-browser web apps while developing cross-browser web extensions. 

### Vision

1) I don't want to worry about cross-browser compatibility, should work everywhere.
2) I want support for familiar web dev tools such as page auto-reload, JS module import, new JS syntax, etc. Without the integration hassle.
3) Actually, from `init` to `test`, to `build`, to `deploy`, I don't want to worry about tooling at any development step. 
4) Sometimes I want to use a JS framework or TypeScript in web extensions. The tool should allow me to do that.
