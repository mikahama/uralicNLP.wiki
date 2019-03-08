UralicNLP provides a Python binding to Turku Finnish Dependency Parser and [Turku Neural Parser](https://turkunlp.org/Turku-neural-parser-pipeline/).

# How to use

UralicNLP currently supports only Finnish for dependency parsing. It requires the [Turku Dependency Parser Docker](https://hub.docker.com/r/kazhar/finnish-dep-parser/) to be configured and running.

If you want to use the latest neural parser, make sure you run it on docker like so

	docker run -d -p 15000:9876 turkunlp/turku-neural-parser:finnish-cpu-plaintext-server