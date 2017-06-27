# Glossary
* Aspect: characterizes the type of layering that a multilayer network can have (e.g., one aspect can be space and another can be time, so a multilayer network can have several layers corresponding to different time points and different locations in space). Another example for an aspect is interaction type.
* Bipartite network: a network in which the nodes are split into two disjoint groups (e.g., plants and pollinators). Edges can occur between nodes of the two groups (e.g., between a plant and a pollinator) but not within a group (e.g., between two plants).
* Diagonal interlayer edge: an edge that connects a node to one of its counterparts on a different layer.
* Diagonally coupled: a type of multilayer network in which the only interlayer edges are diagonal ones.
* Ecological network: a network in which nodes represent ecologically-relevant entities such as individuals, species or patches. The edges between the nodes can represent numerous different types of ecological relationships such as predation, parasitism, mutualism or dispersal.
* Elementary layer: one layer of a multilayer network from a sin- gle type of aspect. For example, one point in time or one type of interaction constitutes an elementary layer.
* Interlayer edge: an edge that occurs between a pair of nodes in two different layers of a multilayer network.
* Intralayer edge: an edge that occurs between a pair of nodes within a layer of a multilayer network (e.g., at one spatial location of a mul- tilayer network in which the layers represent different locations in space).
* Modularity: a network-level property that quantifies the extent to which a network is modular; that is, characterized by groups of species that are highly interconnected and that are poorly connected to species of other groups.
* Multilayer network: a network characterized by several layers that can represent, e.g., different points in time, different points in space, different types of ecological interactions, and so on. In this case, time, space, and interaction type are different aspects of the multilayer network.
* Multi-edge - Matrix. Rows are all possible plant/pollinator pairs. Columns are each site. Values are the counts of interactions. Interpretation is are there interactions on the islands that are not on the mainland.
* Aggregate Multi-edge - Same as regular multi-edge but aggregate by each plant and pollinator.
* Versatility: Identify species that are important because they bridge different interactions, communities, and/or locations.

[http://biorxiv.org/content/biorxiv/early/2017/05/10/112540.full.pdf]


| Metric  | Definition | Citation | Use |
| ------------- | ------------- | ------------- | ------------- |
| Order (S)  | number of nodes (species)  |          | |
| Size (L)  | number of links  |          | |
| Connectance (C_0)  | L/m: number of links/ number of possible links. In a bipartite network (plant x poll)  | Dunne et al. 2002 ; Montoya et al., 2006 ; Vieira & Almeida-Neto, 2015 |good estimate of community stability to perturbation|
| Degree Distribution  | P(k) = N(k)/S, N(k) is number of nodes with degree k edges  |          | identify keystone species (Dunne et al., 2002)|
| Ecological Similarity | Compare both the species and interaction turnover between communities. Partition interactions into: 1) shared by both networks, 2) unique to network 1, 3) unique to network 2  | Poisot et al. 2012 | "While many measures of beta-diversity exist, there is still a lack of comprehensive methodlogy regarding their applications to networks. A large part of the issue stems from the fact that species interactions require the species pair to be shared by both communities, and thus measures of network beta-diversity is strongly constrained by the structure of species co-occurrence." |
| Content Cell  | Content Cell  |          | |