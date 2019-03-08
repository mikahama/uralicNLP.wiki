# What is SemFi and SemUr

[SemFi](https://zenodo.org/record/1463685) is a collection of Finnish words and their syntactic relations. SemFi stores the strength of the syntactic relations between words. [SemUr](https://zenodo.org/record/1463688) is a collection of automatically translated versions of SemFi for other Uralic languages.

# Downloading the models
Use the following script to download the semantic databases

    from uralicNLP import semfi
    lang = "fin"
    semfi.download(lang)

Use `semfi.supported_languages()` to list the possible values for _lang_.

# Queries

## Lookup a word
You can find information stored in SemFi about words with their lemma and pos.

    semfi.get_word("kissa","N", "fin")
    >> {'word': u'kissa', 'compund': 0, 'pos': u'N', 'frequency': 23214, 'relative_frequency': 0.000172062683057, 'id': u'kissa_N'}

You can also list homonyms without explicitly giving the pos.

    semfi.get_words("kuusi", "fin")
    >> [{'word': u'kuusi', 'compund': 0, 'pos': u'N', 'frequency': 3823, 'relative_frequency': 2.83361608221e-05, 'id': u'kuusi_N'}, {'word': u'kuusi', 'compund': 0, 'pos': u'Num', 'frequency': 19897, 'relative_frequency': 0.000147477005461, 'id': u'kuusi_Num'}]

## Find related words

word = semfi.get_word("näätä","N", "fin")
semfi.get_all_relations(word, "fin", sort=True)
