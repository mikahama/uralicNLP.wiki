# Requirements

For semantics functionality, you need to install

    pip install scikit-learn numpy

# Clustering

UralicNLP can cluster documents into semantically meaningful categories using LLM embeddings.

    from uralicNLP.llm import get_llm
    from uralicNLP import semantics

    llm = get_llm("roneneldan/TinyStories-33M")
    texts = ["dogs are funny", "cats play around", "cars go fast", "planes fly around", "parrots like to eat", "eagles soar in the skies", "moon is big", "saturn is a planet"]
    semantics.cluster(texts, llm)
    >>[['dogs are funny', 'parrots like to eat', 'moon is big'], ['cats play around', 'cars go fast', 'planes fly around', 'eagles soar in the skies'], ['saturn is a planet']]

This method will cluster texts into semantically similar clusters. You can use whichever LLM you want ([see more in the LLM documentation](https://github.com/mikahama/uralicNLP/wiki/Large-Language-Models)). **Note: A bigger LLM will give better results than what seen in the example.**

If you need to get the indices instead of the actual texts, you can pass _return_ids=True_.

    semantics.cluster(texts, llm, return_ids=True)
    >>[[0, 4, 6], [1, 2, 3, 5], [7]]

These indices are relative to the _texts_ list that is passed to the method.

The clustering method uses [Affinity Propagation](https://scikit-learn.org/1.5/modules/generated/sklearn.cluster.AffinityPropagation.html) by default, but it is also possible to use [HDBSCAN](https://scikit-learn.org/1.5/modules/generated/sklearn.cluster.HDBSCAN.html) by passing _method="hdbscan"_. The cluster method takes same parameters into account as scikit-learn.

    semantics.cluster(texts, llm, method="hdbscan")
    >>[['dogs are funny', 'moon is big'], ['cars go fast', 'parrots like to eat', 'eagles soar in the skies'], ['cats play around', 'planes fly around', 'saturn is a planet']]

This method is all in all outlined in the following paper that can be cited:

**Hämäläinen, M., Rueter, J., & Alnajjar, K. (2024). [Analyzing Pokémon and Mario Streamers’ Twitch Chat with LLM-based User Embeddings.](https://aclanthology.org/2024.nlp4dh-1.48/) In Proceedings of the 4th International Conference on Natural Language Processing for Digital Humanities (pp. 499-503).**

## Parameters for Affinity Propagation

damping=0.5, max_iter=200, convergence_iter=15, copy=True, preference=None, affinity='euclidean', verbose=False, random_state=None

## Parameters for HDBSCAN

min_cluster_size=2, min_samples=None, cluster_selection_epsilon=0.0, max_cluster_size=None, metric='euclidean', metric_params=None, alpha=1.0, algorithm='auto', leaf_size=40, n_jobs=None, cluster_selection_method='eom', allow_single_cluster=False, store_centers=None, copy=False

# Clustering endangered language texts

To use the [_embed_endangered_ method](https://github.com/mikahama/uralicNLP/wiki/Large-Language-Models#embeddings-for-an-endangered-language) to do the clustering, you can use the following code.

    from uralicNLP.llm import get_llm
    from uralicNLP import semantics

    llm = get_llm("roneneldan/TinyStories-33M")
    endangered_texts = ["Ёртозь ёртовсь кудостонть.", "Теке сялгонзояк те касовксонть арасть.", "Истяяк арсеват.", "Атякштне, кунсолан, сыргойсть омбоцеде.", "Вальмаванть неявить ульцява ардыцят.", "Морат эрзянь моро?"]
    semantics.cluster_endangered(endangered_texts, llm, "myv", "fin")
    >>[['Теке сялгонзояк те касовксонть арасть.'], ['Атякштне, кунсолан, сыргойсть омбоцеде.'], ['Ёртозь ёртовсь кудостонть.', 'Истяяк арсеват.', 'Вальмаванть неявить ульцява ардыцят.', 'Морат эрзянь моро?']]

