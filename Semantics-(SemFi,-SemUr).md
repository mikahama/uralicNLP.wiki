# What is SemFi and SemUr

[SemFi](https://zenodo.org/record/1463685) is a collection of Finnish words and their syntactic relations. SemFi stores the strength of the syntactic relations between words. [SemUr](https://zenodo.org/record/1463688) is a collection of automatically translated versions of SemFi for other Uralic languages.

# Downloading the models
Use the following script to download the semantic databases

    from uralicNLP import semfi
    lang = "fin"
    semfi.download(lang)

Use `semfi.supported_languages()` to list the possible values for _lang_.
