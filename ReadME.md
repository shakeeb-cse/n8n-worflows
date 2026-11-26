# n8n Workflows

Just a repo where I'm saving my n8n automation workflows.

## AI Podcast Generator (`podcast generator.json`)

This workflow takes a topic from the n8n chat, writes a short 2-minute podcast script using Gemini, and converts it into audio with Murf.ai.

### What it uses
- **Trigger:** n8n Chat Trigger
- **Script generation:** Google Gemini (`gemini-3.5-flash-lite`)
- **Voiceover:** Murf.ai API (`Ken` voice, `GEN2`)

### How to run it
1. Download `podcast generator.json` and import it into your n8n workspace.
2. Add your Google Gemini API key to the **Google Gemini Chat Model** node.
3. Open the **Generate Voice Audio with Murfai** HTTP Request node and swap `{Api_key}` in the headers with your own Murf.ai key.
4. Open the chat window, type in a topic, and it will generate the audio file for you.
