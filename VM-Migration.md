Only cold type migrations are supported: Bhyve is not capable of live VM migrations natively, but there is some progress on this topic. To migrate your VM to a different host, do next:
```
pyvm --vmrelpicate test-vm-1 --endpoint 123.12.42.12
```