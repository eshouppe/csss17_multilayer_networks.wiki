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