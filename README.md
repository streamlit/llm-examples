# Streamlit LLM Examples

## Get an OpenAI API key
You can get your own OpenAI API key by following these steps:
1. Go to https://platform.openai.com/account/api-keys.
2. Click on the **+ Create new secret key** button.
3. Enter an identifier name (optional) and click **Create secret key**.

## Enter the OpenAI API key in Streamlit Community Cloud
To set the OpenAI API key as a secret in Streamlit Community Cloud:
1. In the lower-right corner, click **Manage app**, then click the vertical **...** menu and select **Settings**.
2. Open the **Secrets** tab and add your key:
   OPENAI_API_KEY = "xxxxxxxxxx"

## Run it locally

### macOS / Linux
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run Chatbot.py

### Windows (PowerShell)
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run Chatbot.py

### Notes & troubleshooting
- Python 3.13+ / requirements.txt conflicts: Older pins in requirements.txt (such as langchain==0.0.350 requiring numpy<2) may not have prebuilt wheels on Python 3.13+. If you only want Chatbot.py, install the minimal dependencies instead:
  python -m pip install streamlit openai
  python -m streamlit run Chatbot.py
  For the LangChain-based pages in pages/, use Python 3.11 or 3.12 if available.
- Application Control / AppLocker blocks: If .exe shims under .venv\Scripts\ (like pip.exe or streamlit.exe) are blocked by policy, invoke modules through python -m ... or move the project out of restricted folders such as Downloads.
