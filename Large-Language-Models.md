UralicNLP provides a seamless, unified interface to access a variety of powerful large language models, eliminating the need for separate installations or complex setups. With UralicNLP, you can effortlessly switch between different LLMs, saving time and simplifying your workflow while gaining the flexibility to work with the model that best suits your needs—all through a single, streamlined platform.

To put it simply, you can just do:

    llm.prompt("my fancy prompt")
    >>"Result from LLM"

# ChatGPT

To use ChatGPT, you need to `pip install openai`

    from uralicNLP.llm import get_llm
    llm = get_llm("chatgpt", "YOUR API KEY", model="gpt-4o")
    llm.prompt("What is Skolt Sami?")
    >>"Skolt Sami is a Uralic, Sami language spoken by the Skolt Sami people, a small indigenous Finno-Ugric ethnic group ..."
