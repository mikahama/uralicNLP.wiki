# MCP server in UralicNLP (UralicMCP)

UralicNLP makes it possible to use transducers and dictionaries with an LLM through the MCP protocol. Generation, analysis, lemmatization, segmentation and dictionary lookup are supported.

**New!** You can also use the deployed version: https://uralicmcp-rahti.rahtiapp.fi/mcp 

.. or run the server locally

To start the MCP server, run:

    python -m uralicNLP.uralicMCP

This will start the server and show the port it's listening. The server runs in streamable HTTP mode in http://localhost:8000/mcp.

Hämäläinen, M. & Rueter, J. (2025) [UralicMCP: Turning LLMs into Experts in Endangered Languages with MCP](https://www.researchgate.net/publication/398478973_UralicMCP_Turning_LLMs_into_Experts_in_Endangered_Languages_with_MCP). In Lightning Proceedings of the 10th International Workshop on Computational Linguistics for Uralic Languages

Example settings to connect to UralicMCP:

<img width="559" alt="uralicmcp_connection_example" src="https://github.com/user-attachments/assets/2c5df1cd-73d9-4ea9-ba30-9b3305ee50f4" />


# JSON for LM Studio

    {
      "mcpServers": {
        "UralicMCP": {
          "url": "http://localhost:8000/mcp"
        }
      }
    }

# How to use with Jan.ai

[Jan.ai](https://www.jan.ai/) is a neat tool that lets you run local LLMs and commercial LLMs over an API. Here's how to connect it to UralicMCP.

1. Go to Settings -> MCP Severs -> +
2. Enter the following settings

<img width="772"  alt="janai_add_uralicmcp" src="https://github.com/user-attachments/assets/951baee1-cc0b-4ff9-a9e9-d16320e6a451" />

3. Make sure that UralicMCP is enabled (check the toggle)
4. When you start a new chat you, will see a small icon that shows which tools are in use

Here are some examples:

<img width="1534" alt="janai_uralicmcp_translate_erzya" src="https://github.com/user-attachments/assets/c532439f-acd4-4078-9a77-a09d9f8f6e25" />

<img width="1534"  alt="uralicmcp_translation_success" src="https://github.com/user-attachments/assets/5a09b9ba-cb06-4f29-b887-0a99c8d6f43f" />


