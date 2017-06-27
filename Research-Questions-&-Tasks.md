Questions for Dr. De Bacco
1. Multi-degree / Multi-edge / Versatility / Reducibility (Jensen-Shannon Ent.) / Beta-Diversity
2. Metanetwork vs Inter-Layer Edge (node-node inter-layer vs. plant-pollinator network of networks)
3. How to incorporate measures of distance into a network topology, esp. with multi-layer?
4. Spatial multi-layer network reference? 
5. Any other metrics that would be useful?
6. Many beta-diversity metrics -- is there one that is best fit for our question?
7. For the math we know -- does it make sense to have different types of edges (intra-layer interactions & inter-layer distance/similarity)? Or should we only have the same type of edges between layers and within layers?
8. Null model -- scramble distances or similarities between sites? Any suggestions for a simple null model?

## An ongoing list of research questions

In the plant-pollinator system across the Canary Islands and NW Sahara Desert, we will employ a multi-site network analysis, wherein local interaction networks exist in a meta-community landscape. This meta-community context requires representation of the individual site communities into a multi-layer network or network-of-networks.

Challenges:
1. Species are shared across sites and two nodes in the whole network could represent the same species.
2. Networks are connected by species movement; however, we do not have that data, only static site PP networks.

### Network Questions

**Basic:**

1. [Vale, Ella, Deepa] Look into multilayer network metrics & mathematics behind them
2. [Vale, Deepa, & Surendra] Plot distance map between sites
3. [Emily] Multilayer python package
4. [Surendra] Looking into multilayer visualization 
5. [Kayla] Gather ecological data
6. [Kayla] Start exploring ecological questions (are there clear specialists & generalists?)

**Advanced:**

1. Make a null model by randomizing (or using some distribution) the distance between sites and compare the multi-layer network patterns between the null model and the original dataset. Does distance matter and can we evaluate it with this network approach?
2. Discussion -- what happens if there is no interaction between the layers?

### Main Ecological Questions

1. Island Biogeography Theory: Are island communities subsets of the mainland community?
* Look at 'multi edges' - do they all have a component in the layer of the mainland? If there are any edges without a component in the dimension of the mainland layer then this is a pair of nodes with interaction that is specific to an island and not present on mainland.
* Could also use 'reducibility': “In a network in which each layer is a different community, [reducibility] indicates which of the communities contain unique species and/or interactions.”
* Versatility: a general centrality measure that considers node importance across multiple layers. This could be useful to explore how important a species is between locations and within the bipartite network. Are mainland species more central across the sites? [https://www.researchgate.net/publication/260161462_Identifying_compartments_in_presence-absence_matrices_and_bipartite_networks_Insights_into_modularity_measures?el=1_x_8&enrichId=rgreq-287692318116c5dfb9802ef45d18be90-XXX&enrichSource=Y292ZXJQYWdlOzMwNTIyMTU2NjtBUzo0NzUxMTU1MTIxNzY2NDFAMTQ5MDI4Nzc3MzE5OA==]
* 

2. Specialists & Generalists: What is the pattern of generalists vs specialists across the 14 sites?
* 'Node degree correlation across layers' could answer whether generalists and specialists staying so across all / most layers.
* Beta diversity -- how do networks vary in space and connect this variation to distances between sites. The original paper looked into beta-diversity, but maybe the multi-layer network beta diversity metric can give us new insight, if it is indeed different.

3. Identify the most central agents in the entire network and remove them and see what happens -- does the plant-pollinator network collapse?

### Future Work

1. Pollinator-Pollinator Ratio: Usually there are 2.5x pollinators:plants. Do we observe this ratio across the mainland and island communities? If we lose the pollinators, do the plants disappear? If we lose plants, will the pollinators disappear?
2. Ecological correlates: Gather rain and window data for Jan-April (year) in which this dataset was collected and see if those metrics 