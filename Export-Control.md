## Cryptography ##

The only part of N2A that touches on cryptography is the SSH bridge used to communicate with remote systems. Currently this is provided by the [JSch library](http://www.jcraft.com/jsch). According to messages on [JCraft's mailing list](https://sourceforge.net/p/jsch/mailman/jsch-users/thread/71FD407BA30CA04D8592CE08E48A036303FB1371@cdptl05a.icn.siemens.it), the JSch library does not directly implement any encryption, but instead relies on Java Cryptography Extension (JCE) and providers that come the with Java Virtual Machine (JVM).

Here is an excerpt from the list:

> I can not understand what you mean 'empty', but it is right that
jsch will use AES encryption through the AES implementation provided=20
by JCE(Java Cryptography Extension) provider included in J2SE 1.5(and
later).
> So, jsch does not implement any encryption functions by itself and
jsch does not include any java byte code for encryption in its jar file.
>
>
> Sincerely,
>
> Atsuhiko Yamanaka
>
> JCraft,Inc.


## Neuromorphic Processors ##

US export control laws limit the distribution of software used in the _development_ of neuromorphic processors. Since this tool is used only to program such processors, not engineer them, we believe that backends for neuromorphic processors are permissible in the public release.