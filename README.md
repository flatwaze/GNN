## Stack: torch, torch-geometric, numpy.

We often encounter situations where we know that some object is connected with certain others and the types of those relations remain unknown. The problem is to predict those relations based on the known connections and relations.  

More formally, we have a training knowledge graph $\mathcal{G}_{train}$ and a new node that does not belong to it. Moreover, we have a set of edges $\mathcal{E}$ that connect the new node with some nodes from $\mathcal{G}_{train}$. The goal is to predict the relations for this set.  

RGNN_prediction --- main notebook where the model and key concept are described. The Model is trained on the Cora dataset. 


GML_playbook.ipynb --- contains some basic markdowns on classical Machine Learning on graphs with some toy-problems examples.
