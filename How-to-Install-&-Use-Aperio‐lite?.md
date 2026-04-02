[📖 README](https://github.com/BaiGanio/aperio?#readme) | [🏠 WIKI](https://github.com/BaiGanio/aperio/wiki)
# How to Install & Use Aperio-lite?
## Before You Start — What You Need
 
| Requirement | Details |
|---|---|
| **Operating system** | macOS or Linux *(Windows users: run `START.ps1` in PowerShell instead)* |
| **Internet** | During the first-time setup to download the AI model and dependencies. |
| **No Internet?** | Everything works fully offline. NOTE: `fetch_url` tool will won't work. |
| **Disk space** | Between 3 GB and 20 GB free, depending on the AI model |
| **How to choose?** | The script selects `Best Fit` for your machine *(see the Model Tiers section below)* |
| **RAM** | 4 GB minimum. More RAM = smarter AI model selected automatically. |

> 🦺NOTE: Everything runs locally on your machine. No cloud. No subscriptions. No data leaving your computer.   
> 💡NOTE: No technical knowledge required. The script handles everything.    
> ❗NOTE: Windows instructions are currently in progress. This page will be updated once we are ready.
---

> OPTION: EASY (MacOS/Linux)

> - Download the latest version, unzip and open in `Finder`.
> - Look for file name called `start.sh`.
> - Mark it, right click on it and select `Make Alias`.
> - Name the new file `Aperio` or by your choice.
> - Drag the alias to the Desktop folder on the left sidebar in Finder.
>   - ❗Dragging to the Desktop itself wont work. Should be in Finder app.
> - Just double-click the file on the Desktop like a normal app!
> - Follow the installation instructions - (one-time setup)
> - The application will automatically open the default browser at `http://localhost:31337`

---

> OPTION: TECHNICAL (MacOS/Linux)

> Open terminal in the project root
> Run `chmod +x START.sh` - grant permission to the main script just in case
> Follow the installation instructions - (one-time setup)
> Open browser at `http://localhost:31337`

> Q: Future use?

> - Just double-click the file in Finder like a normal app!
> - If you have made an Alias, same - double click from Desktop
> - For a terminal geeks - `./start.sh` in the project root

---

### Q: How to Run It? What Are the Requirements?
### A: You Do Not Need Additional Software or/and Hardware Acceleration.
<details>
  <summary><h3>Example:</h3></summary>

> 1. Open a Terminal window.
> 2. Navigate to the folder where `START.sh` lives:
>   ```bash
>   cd /path/to/aperio-lite
>   ```
> 3. Make the script executable (one time only):
>   ```bash
>   chmod +x START.sh
>   ```
> 4. Run it:
>   ```bash
>    ./START.sh
>   ```

> That's it. The script takes over from here. Read below to understand exactly what it does and why.
</details>

### Q: What Is This Script Doing on First Run?

<a name="first-run"></a>
<details>
  <summary><h3>A: On First Run There is System Check and Best Fit AI Model Proposal</h3></summary>

> ### Step 1 — Port Check   
> The app runs on port `31337`. The script checks whether anything else is already using that port.   
> If the port is busy, you'll be asked:   
>   ```bash
>   Port 31337 is busy. Kill existing process and restart? (y/n)
>   ```    
> **Y** — stops the conflicting process and continues   
> **N** — exits safely so you can investigate first   

> **Why?** - Two servers can't share the same port. This prevents a silent failure where the app starts but is unreachable.

> ### Step 2 — Node.js Check  
> The app's server is written in JavaScript, so it needs Node.js (version 18 or newer) to run.   
> If Node.js is missing, you'll be asked if you want to install it. Choosing **Y** installs it automatically using your system's package manager — Homebrew on macOS, NodeSource on Linux.  

> **Why?** - Node.js is the runtime engine — without it, the server simply cannot start. 
> <p align="right">[<a href="#first-run">Back to top ↑</a>]</p>

> ### Step 3 — Ollama Check   
> Ollama is the tool that runs AI language models locally on your machine. It's what allows Aperio-lite to work completely offline after setup.   
> If Ollama is missing, you'll be asked if you want to install it. Choosing **Y** runs the official Ollama installer automatically.    

> **Why?** - Ollama is the engine that powers all AI features. It manages downloading, running, and communicating with the language model.   
> <p align="right">[<a href="#first-run">Back to top ↑</a>]</p>

> ### Step 4 — Starting the Ollama Server
> Once Ollama is installed, its background service needs to be running before any model can be used. The script checks if it's already active by pinging it on port `11434`.       
> If it's not running, the script starts it automatically and waits up to 20 seconds for it to become ready.      

> **Why?** - Ollama operates as a local API server. The app sends requests to it just like a web request, so it must be listening before anything else can happen.   
> <p align="right">[<a href="#first-run">Back to top ↑</a>]</p>

> ### Step 5 — Hardware Analysis & Model Selection   
> The script reads your total RAM and free disk space, then suggests the best AI model your machine can run comfortably.       
> | RAM | Model selected | Download size |   
> |---|---|---|
> | 4 GB or less | `qwen2.5:3b` | ~2 GB |
> | 5 – 8 GB | `llama3.1:8b` | ~5 GB |
> | 9 – 12 GB | `qwen3:8b` | ~5 GB |
> | 16 – 31 GB | `qwen3:14b` | ~9 GB |
> | 32 GB+ | `deepseek-r1:32b` | ~19 GB |   
> You'll see a hardware summary and be asked:  
>   ```bash
>   👉 Use the Best Fit model above? (y/n)
>   ```    
>  - **Y** — proceeds with the recommended model
>  - **N** — opens a manual selection menu where you can pick any tier yourself
> If you pick a model larger than your RAM supports, the script will warn you that it will run very slowly and ask for confirmation before continuing.   

> **Why?** - Running a model that's too large for your RAM forces the system to use slow disk swap, making the AI essentially unusable. The auto-selection ensures a good experience out of the box.   
> <p align="right">[<a href="#first-run">Back to top ↑</a>]</p>

> ### Step 6 — Downloading the AI Model    
> The selected language model is downloaded via `ollama pull <model-name>`. This is a **one-time download**. Progress is shown in the terminal. Depending on your internet speed and the model size, this can take anywhere from a few minutes to half an hour.   

> **Why?** - The model file is the AI's "brain". It must be stored locally so the app can run it without any internet connection after setup.   
> <p align="right">[<a href="#first-run">Back to top ↑</a>]</p>

> ### Step 7 — Downloading the Embedding Model  
> A second, smaller model called `mxbai-embed-large` is also downloaded. This is the "vector engine" — it converts text into mathematical representations used for search and memory features.      

> **Why?** - Language models answer questions, but they can't search efficiently on their own. The embedding model enables semantic search: finding relevant information by meaning, not just keyword matching. This powers LanceDB, the local vector database used internally by Aperio-lite.       
> <p align="right">[<a href="#first-run">Back to top ↑</a>]</p>

> ### Step 8 — Installing App Dependencies        
> The script runs:    
>   ```bash
>   npm install @lancedb/lancedb uuid ollama     
>   ```    
> | Package | Purpose |
> |---|---|
> | `@lancedb/lancedb` | Vector database for local semantic search |
> | `uuid` | Generates unique IDs for internal records |
> | `ollama` | JavaScript client to talk to the Ollama server |

> **Why?** - These packages are what connect the app's interface to the AI model and the search engine running on your machine.           
> <p align="right">[<a href="#first-run">Back to top ↑</a>]</p>

> ### Step 9 — Self-Patch *(the smart bit)*          
> After everything is installed successfully, the script writes your chosen model name directly back into itself:        
>   ```bash
>   # Before first run:
>   OLLAMA_MODEL=""
>
>   # After first run (example):
>   OLLAMA_MODEL="qwen3:14b"   # ← or whatever was chosena     
>   ```    

> **Why?** - The next time you run `START.sh`, it reads this value, confirms the model is already installed locally, and skips the entire setup flow — going straight to launching the server. No questions, no downloads, no waiting. Just instant startup every time after the first run.               
> <p align="right">[<a href="#first-run">Back to top ↑</a>]</p>

> ### Step 10 — Launch           
> The app server starts in the background and your browser opens automatically to:            
>   ```bash
>   http://localhost:31337
>   ```    
> The terminal window keeps the server alive. **Do not close it** while you're using the app.    
          
> <p align="right">[<a href="#first-run">Back to top ↑</a>]</p>

</details> 

### Q: I should Make This Every Single Run? 

<a name="every-other-run"></a>
<details>
  <summary><h3>A: You Can Make it Double-Clicked on The Desktop.</h3></summary><br>

> Just double-click `START.sh` or run `./START.sh` in the terminal.    
> The script will:    
>  1. Check the port (as always, just in case)    
>  2. See that `OLLAMA_MODEL` is already set in the file    
>  3. Confirm the model is installed locally    
>  4. Skip everything else    
>  5. Start the server and open the browser   

> That's it. The script takes over from here. Read below to understand exactly what it does and why.   

> **Total time from running the script to the app being open: typically 3–5 seconds.**

> Nothing is re-downloaded. Nothing is re-installed. No questions are asked.
</details>

### Q: How to Stop and Uninstall Aperio?

<details>
  <summary><h3>A: Aperio is easy for Remove/Uninstall.</h3></summary><br>

> In the terminal window where `START.sh` is running:         
> - **Press Enter once** → begins shutdown    
> - **Press any key** → closes the terminal window    

> Or simply close the terminal window directly. The app will stop automatically when the terminal closes.
</details>

### Q: How to Troubleshoot Errors?

<details>
  <summary><h3>A: Errors are Visual in The Terminal it's Your default.</h3></summary><br>
      
> ERROR: **"Port 31337 is already in use"**    
> The app is probably already running. Open your browser and go to `http://localhost:31337`.    
> If you want a fresh restart, choose **Y** when > the script asks to kill the existing process.  

> ERROR: **"Ollama failed to start after 20 seconds"**    
> Try starting Ollama manually first:    
> ```bash    
> ollama serve   
> ```    
> Wait for it to print `Listening on 127.0.0.1:11434`, then run `START.sh` again in a new terminal tab.  

> ERROR: **"Error: pull model manifest: file does not exist"**    
> The model name stored in `START.sh` may be outdated. Open `START.sh` in a text editor, find the line `OLLAMA_MODEL="..."` and clear it back to:    
> ```bash    
> OLLAMA_MODEL=""    
> ```   
> This forces the setup flow to run again and re-select a valid model.

> ERROR: **"Error: pull model manifest: file does not exist"**     
> The model name stored in `START.sh` may be outdated. Open `START.sh` in a text editor, find the line `OLLAMA_MODEL="..."` and clear it back to:     
> ```bash     
> OLLAMA_MODEL=""    
> ```    
> This forces the setup flow to run again and re-select a valid model.

> ERROR: **"It runs but the AI responses are extremely slow"**     
> You may have manually selected a model too large for your RAM. Reset `OLLAMA_MODEL=""` in `START.sh` as described above and let the auto-selection pick a better fit.

> ERROR: **"npm: command not found" after Node.js was installed**     
> Close your terminal and open a fresh one. The PATH update from the Node.js installer only takes effect in new terminal sessions.

</details>

### Q: What Gets Installed on The System? How Do I know It is SAFE?

<details>
  <summary><h3>A: Nothing is sent to any external server after the initial download.</h3></summary>

> | Tool | Location | Can be removed? |
> |---|---|---|
> | Node.js | System-wide (`/usr/local`) | Yes, via `brew` or `apt` |
> | Ollama | System-wide (`/usr/local/bin`) | Yes, via uninstall script |
> | AI model | `~/.ollama/models/` | Yes, delete the folder |
> | Embed model | `~/.ollama/models/` | Yes, same folder |
> | `node_modules` | Inside the app folder | Yes, delete the folder |  

> All AI processing happens on your own hardware.
</details>

### Q: How to Switch to a Different Model? I have models on my system??

<details>
  <summary><h3>A: Use Model Tiers</h3></summary>

> Open `START.sh` in any text editor and find this line near the top:   
> ```bash
> OLLAMA_MODEL="qwen3:14b"   # ← or whatever is currently set
> ```  

> Change it back to empty:
> ```bash
> OLLAMA_MODEL=""
> ```

> Or, to check what models you already have installed, run in your terminal:
> ```bash
> ollama serve
> ollama list
> ```

> Then set your preferred model from that list directly:    
> ```bash
> OLLAMA_MODEL="qwen3:8b"   # or whatever you have downloaded
> ```

> Save the file and run `./START.sh` again. The full setup flow will run once more, letting you pick a new model. After that, the script patches itself again with the new choice.
</details>

---
