Only cold type migrations are supported: Bhyve is not capable of live VM migrations natively, but there is some progress on this topic. To migrate your VM to a different host in an "offline" mode, do next:
```
pyvm --vmrelpicate test-vm-1 --endpoint 123.12.42.12
```
Run it twice, just to make sure all the snapshots were transferred.

<br>

Then on the endpoint host run this:
```
pyvm --vmcireset --oldvm test-vm-1 --newvm production-vm-100
```
It will reset the VM IP address, and some other parameters, so it can be used on a new host.