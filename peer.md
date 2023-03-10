# Peer

A *peer* is a node on the [network](Network). 

Peers can host [Agents](Agent) and also a set of [Proxies](Proxies) that are the local representation of remote *Agents*.

All *Peers* share a common [Network Domain](NetworkDomain).

One can create a local Proxy to a remote agent by saying:

```c#
var local = remote.CreateProxy<Type>(Pathname | Id);
```

All proxies return [Futures](Future). Arguments can be passed by value, reference, or const-reference.
