# Execstack Flag in RHEL SELinux-enforced distributions.

Due to old versions of some packages used in the framework an ImportError exception can be raised during the execution. This behavior was detected in [SELinux-enforced](https://www.redhat.com/en/topics/linux/what-is-selinux) distributions like Fedora (and other RHEL). 
To allow to the package to be correctly imported and executed, the user must remove a flag set on the package that doesn't allow to execute instructions on the stack for security reasons. 
This flag can be temporary removed thanks to _execstack_ program which sets, clears or queries [executable stack](https://wiki.gentoo.org/wiki/Hardened/GNU_stack_quickstart#:~:text=Causes%20of%20executable%20stack%20markings) flag of ELF binaries and shared libraries. 

![error_trace](https://i.imgur.com/e8Upjf0.png)

To _temporary_ remove this flag, `execstack -c <path-to-venv-lib-or-so>` can be performed.

