Based on Pi/Rho/Zeta [Proxy](Proxy) and [Agent](Agent) objects.

* **[Registry](Registry)** One Computer, many Objects. [ObjectId](ObjectId) is an Int. Spatially close. Objects (including Avatars) can and will migrate between Registries often.

* **[Domain](Domain)** Many Registries, across a network that shares spatially close entities like [Avatars](Avatar). ObjectId Is is a Registry Guid and an Int. Domains are collections of Registries based on nearest-neighbor heuristics. Domains deal with Entity migration between Registries. DOmains will have to deal with 'ghost' Entities that are transitioning between Registries.

* **[Federation](Federation)** Collection of Domains. Implements INetworkKernel.

Going to need a fast (C++/ASM) Voronoi diagram creator that is preferably inaccurate but uses the previous state to make a new state.