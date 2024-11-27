# Requirements

For semantics functionality, you need to install

    pip install scikit-learn numpy

# Clustering

UralicNLP can cluster documents into semantically meaningful categories using LLM embeddings.

    from uralicNLP.llm import [get_llm](https://github.com/mikahama/uralicNLP/wiki/Large-Language-Models)
    from uralicNLP import semantics

    llm = get_llm("roneneldan/TinyStories-33M")
    texts = ["dogs are funny", "cats play around", "cars go fast", "planes fly around", "parrots like to eat", "eagles soar in the skies", "moon is big", "saturn is a planet"]
    semantics.cluster(texts, llm)
    >>[['dogs are funny', 'parrots like to eat', 'moon is big'], ['cats play around', 'cars go fast', 'planes fly around', 'eagles soar in the skies'], ['saturn is a planet']]

This method will cluster texts into semantically similar clusters. You can use whichever LLM you want ([see more in the LLM documentation](https://github.com/mikahama/uralicNLP/wiki/Large-Language-Models)).

If you need to get the indices instead of the actual texts, you can pass _return_ids=True_.

    semantics.cluster(texts, llm, return_ids=True)
    >>[[0, 4, 6], [1, 2, 3, 5], [7]]

These indices are relative to the _texts_ list that is passed to the method.