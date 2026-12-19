<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
    <img src="assets/banner-light.svg" alt="Brian Kerio, Machine Learning Engineer" width="100%">
  </picture>
</p>

<p align="center">
  Machine Learning Engineer at <a href="https://www.millenium.co.ke/">Millenium Solutions E.A Ltd</a> &nbsp;·&nbsp; Co-Founder at <a href="https://www.cognisync.co.ke/">Cognisync Solutions</a> alongside <a href="https://github.com/Jay254">Jay Yegon</a>, a US-based Machine Learning Engineer
</p>

<p align="center">
  <a href="https://briankerio.com"><img src="https://img.shields.io/badge/briankerio.com-black?style=flat-square&logo=google-chrome&logoColor=white" alt="Website"></a>
  <a href="https://linkedin.com/in/BrianKerio"><img src="https://img.shields.io/badge/LinkedIn-black?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://x.com/@realbrianKerio"><img src="https://img.shields.io/badge/@realbrianKerio-black?style=flat-square&logo=x&logoColor=white" alt="X"></a>
  <a href="mailto:briankerio47@gmail.com"><img src="https://img.shields.io/badge/Email-black?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/headings/about-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/headings/about-light.svg">
  <img src="assets/headings/about-light.svg" alt="About Me" height="30">
</picture></h2> 

I'm [Brian Kerio](https://www.briankerio.com), a Machine Learning Engineer who builds LLMs from first principles, fine-tunes open models, and turns them into products people actually use, across payments, IoT, healthcare and agriculture.

- **Models from first principles:** GPT- and Claude-style transformers rebuilt layer by layer in PyTorch and pure Python.
- **Big models, lean hardware:** Qwen3-4B fine-tuned with QLoRA on a single 16 GB GPU and served through secure REST APIs.
- **Mission-critical systems:**
  - **Payments:** M-Pesa integrations on the Daraja API, from STK Push and callbacks to payment-status checks, powering cashless student wallets with ZKTeco biometric enrollment.
  - **Utilities:** prepaid metering and token vending integrated with the PrismToken API, NCBA Bank and M-Pesa.
  - **Healthcare:** a live emergency operations center for Machakos County Level 5 Hospital, with incident dispatch, real-time ambulance GPS tracking, a responder mobile app and 3CX call integration.
- **Intelligence at the edge:**
  - **Pay-to-access terminals:** an ESP32 keypad and LCD unit that triggers an M-Pesa STK Push and unlocks a gate by servo once payment is verified.
  - **Sensor-to-app pipelines:** ESP32 ultrasonic sensors streaming live readings to a Django server and a Flutter mobile app.

Have an ambitious idea in AI, payments or IoT? Let's build it together.


<br>

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/headings/connect-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/headings/connect-light.svg">
  <img src="assets/headings/connect-light.svg" alt="Let's Connect" height="30">
</picture></h2>
<p>
  <a href="https://linkedin.com/in/BrianKerio">
    <img src="https://img.shields.io/badge/LinkedIn-black.svg?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>
  <a href="https://x.com/@realbrianKerio">
    <img src="https://img.shields.io/badge/X-black.svg?style=for-the-badge&logo=X&logoColor=white" alt="X">
  </a>
  <a href="mailto:briankerio47@gmail.com">
    <img src="https://img.shields.io/badge/Email-black.svg?style=for-the-badge&logo=gmail&logoColor=white" alt="Email">
  </a>
  <a href="https://briankerio.com">
    <img src="https://img.shields.io/badge/Website-black.svg?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>

---

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/headings/projects-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/headings/projects-light.svg">
  <img src="assets/headings/projects-light.svg" alt="Selected Projects" height="30">
</picture></h2>

A selection of research, production systems and open guides. More detail on each is at [briankerio.com/projects](https://briankerio.com/projects).

### Large Language Models

<table>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/llm">LLM Architecture</a></b><br>
      <sub><a href="https://github.com/BKerio/llm">Source</a></sub>
    </td>
    <td width="600" valign="top">
      A GPT- and Claude-style language model built from scratch in PyTorch. One notebook per component, from tokenization and self-attention through training, text generation and quantization.<br><br>
      <code>PyTorch</code> <code>Python</code> <code>tiktoken</code> <code>Gensim</code> <code>Jupyter</code>
    </td>
  </tr>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/fine-tune-Qwen-model">Dyniq-Qwen-1</a></b><br>
      <sub><a href="https://github.com/BKerio/fine-tune-Qwen-model">Source</a></sub>
    </td>
    <td width="600" valign="top">
      Qwen3-4B fine-tuned with QLoRA on a single 16 GB T4. Trains <b>0.81%</b> of parameters, cuts model memory from about 8 GB to <b>2.4 GB</b>, and serves the adapter through an authenticated REST API.<br><br>
      <code>PyTorch</code> <code>Transformers</code> <code>PEFT</code> <code>QLoRA</code> <code>Flask</code>
    </td>
  </tr>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/SquirrelGPT">SquirrelGPT</a></b><br>
      <sub><a href="https://github.com/BKerio/SquirrelGPT">Source</a></sub>
    </td>
    <td width="600" valign="top">
      A GPT trained from scratch in under <b>100 lines</b> of pure Python, with its own autograd engine, tokenizer and optimizer. No ML frameworks.<br><br>
      <code>Python</code> <code>Standard library only</code>
    </td>
  </tr>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/Tokenization">LLM Tiktokenizer</a></b><br>
      <sub><a href="https://github.com/BKerio/Tokenization">Source</a> &nbsp;·&nbsp; <a href="https://tiktokenization.vercel.app/">Live site</a></sub>
    </td>
    <td width="600" valign="top">
      A token counter and visualizer showing how GPT, Llama, Qwen and DeepSeek models split text, with token IDs and a chat mode.<br><br>
      <code>FastAPI</code> <code>React</code> <code>tiktoken</code> <code>Hugging Face</code>
    </td>
  </tr>
</table>

### Applied Machine Learning

<table>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/Briantumor-classification">Brain Tumor Classification</a></b><br>
      <sub><a href="https://github.com/BKerio/Briantumor-classification">Source</a></sub>
    </td>
    <td width="600" valign="top">
      Classifies brain MRI scans into four categories with <b>97.56%</b> test accuracy using transfer learning on Xception. Includes a Streamlit app with saliency maps and plain-language explanations.<br><br>
      <code>TensorFlow</code> <code>Keras</code> <code>OpenCV</code> <code>Streamlit</code> <code>Gemini API</code>
    </td>
  </tr>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/Diabetes-prediction">Diabetes Risk Prediction</a></b><br>
      <sub><a href="https://github.com/BKerio/Diabetes-prediction">Source</a></sub>
    </td>
    <td width="600" valign="top">
      A reproducible pipeline that trains, tunes and compares classifiers on diagnostic data, evaluated on F1, ROC-AUC and Matthews correlation.<br><br>
      <code>scikit-learn</code> <code>Pandas</code> <code>NumPy</code> <code>Matplotlib</code>
    </td>
  </tr>
</table>

### Production Platforms

<table>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/Tokens">Tokenpap</a></b><br>
      <sub><a href="https://github.com/BKerio/Tokens">Source</a> &nbsp;·&nbsp; <a href="https://api.tokenpap.com/">Live site</a></sub>
    </td>
    <td width="600" valign="top">
      Smart metering and vending for prepaid electricity and water. Payments from M-Pesa and NCBA Bank are turned into STS meter tokens delivered by SMS.<br><br>
      <code>Fastify</code> <code>React</code> <code>PostgreSQL</code> <code>PrismToken API</code> <code>M-Pesa</code> <code>NCBA Bank</code>
    </td>
  </tr>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/MACHAKOS-NMS">Machakos Emergency Operations Center</a></b><br>
      <sub><a href="https://github.com/BKerio/MACHAKOS-NMS">Source</a> &nbsp;·&nbsp; <a href="https://eoc-mcg.brighton.co.ke">Live site</a></sub>
    </td>
    <td width="600" valign="top">
      Emergency dispatch for Machakos County Level 5 Hospital, with live ambulance tracking, a responder mobile app, bulk SMS and 3CX call integration.<br><br>
      <code>Fastify</code> <code>Prisma</code> <code>PostgreSQL</code> <code>Redis</code> <code>Socket.IO</code> <code>React Native</code>
    </td>
  </tr>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/SmartPOS">SmartPOS (Better Fork)</a></b><br>
      <sub><a href="https://github.com/BKerio/SmartPOS">Source</a> &nbsp;·&nbsp; <a href="https://betterfork.millenium.co.ke/">Live site</a></sub>
    </td>
    <td width="600" valign="top">
      School cafeteria point of sale with prepaid student wallets, M-Pesa top-ups by parents, spending limits and fingerprint payments.<br><br>
      <code>React</code> <code>Fastify</code> <code>Prisma</code> <code>PostgreSQL</code> <code>.NET 8</code> <code>ZKTeco SDK</code> <code>Daraja API</code>
    </td>
  </tr>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/Kaziyangu">Millenium Task Coordination Platform</a></b><br>
      <sub><a href="https://github.com/BKerio/Kaziyangu">Source</a> &nbsp;·&nbsp; <a href="https://tasks.millenium.co.ke/">Live site</a></sub>
    </td>
    <td width="600" valign="top">
      Internal operations hub for daily work logs, the sales pipeline, intern attendance and team scheduling, with a WhatsApp bot for logging tasks on the go.<br><br>
      <code>React</code> <code>Fastify</code> <code>Prisma</code> <code>PostgreSQL</code> <code>Socket.IO</code> <code>WhatsApp API</code>
    </td>
  </tr>
</table>

### Payments, IoT and Mobile

<table>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/PoolPay-Automation">PoolPay Automation</a></b><br>
      <sub><a href="https://github.com/BKerio/PoolPay-Automation">Source</a></sub>
    </td>
    <td width="600" valign="top">
      An ESP32 access terminal that takes a phone number and amount on a keypad, triggers an M-Pesa STK Push, and unlocks the gate once payment is confirmed.<br><br>
      <code>ESP32</code> <code>C++</code> <code>Node.js</code> <code>TypeScript</code> <code>MongoDB</code> <code>Daraja API</code>
    </td>
  </tr>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/mpesa-daraja">M-Pesa Daraja Integration Guide</a></b><br>
      <sub><a href="https://github.com/BKerio/mpesa-daraja">Source</a></sub>
    </td>
    <td width="600" valign="top">
      An end-to-end guide to accepting M-Pesa payments, from credentials to callbacks and status queries, with complete reference apps in Node.js and Django.<br><br>
      <code>Daraja API</code> <code>Node.js</code> <code>React</code> <code>MongoDB</code> <code>Django</code>
    </td>
  </tr>
  <tr>
    <td width="250" valign="top">
      <b><a href="https://github.com/BKerio/3D-Drones-flutter">Farmly</a></b><br>
      <sub><a href="https://github.com/BKerio/3D-Drones-flutter">Source</a></sub>
    </td>
    <td width="600" valign="top">
      Fly a 3D farm drone over Kenyan farms from a phone: pre-flight checks, auto-pilot crop scanning and pest spot-spraying. Drawn by a custom software renderer, with no game engine.<br><br>
      <code>Flutter</code> <code>Dart</code> <code>Android</code> <code>iOS</code> <code>Web</code>
    </td>
  </tr>
</table>


<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/headings/techstack-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/headings/techstack-light.svg">
  <img src="assets/headings/techstack-light.svg" alt="Tech Stack" height="30">
</picture></h2>

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=FFD43B)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge)

### Machine Learning & Deep Learning
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

### LLMs & Generative AI
![Hugging Face](https://img.shields.io/badge/Hugging_Face_Transformers-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![PEFT / QLoRA](https://img.shields.io/badge/PEFT_%2F_QLoRA-2E7D32?style=for-the-badge)
![tiktoken](https://img.shields.io/badge/tiktoken-412991?style=for-the-badge)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Llama](https://img.shields.io/badge/Llama-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![Qwen](https://img.shields.io/badge/Qwen-615CED?style=for-the-badge)
![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-000000?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Gemini_API-886FBF?style=for-the-badge&logo=googlegemini&logoColor=white)
![Kimi](https://img.shields.io/badge/Kimi_AI-1E293B?style=for-the-badge)

### Data Science & Experimentation
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-0C55A5?style=for-the-badge&logo=scipy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

### Model Serving, MLOps & Compute
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Feast](https://img.shields.io/badge/Feast-036AEA?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCA1MDAgNTAwIiBmaWxsPSIjZmZmIj48cGF0aCBkPSJNMjUxLjIgNmMuNSAxLjUgMiAxLjcgMy4yIDIuNHExOS43IDExLjUgMzkuNSAyMi45YTExLjIgMTEuMiAwIDAgMSAzLjIgMi4xIDE0LjMgMTQuMyAwIDAgMS00LjYgMy4xUTE5MS43IDk0LjcgOTAuOCAxNTIuOGE4IDggMCAwIDAtNC43IDguMXEuMiA4OS45IDAgMTc5LjdhNi45IDYuOSAwIDAgMCAzLjkgN2MxMy4xIDcuMyAyNiAxNC45IDM5IDIyLjRhOC44IDguOCAwIDAgMCAzLjggMS43IDEwLjkgMTAuOSAwIDAgMCAuNC00LjVxMC04OS4xIDAtMTc4LjNhMjQuNyAyNC43IDAgMCAwIDAtMyA0LjMgNC4zIDAgMCAxIDIuNi00LjdjNS40LTIuOSAxMC42LTYuMSAxNS45LTkuMVEyNDYuNSAxMTcuNCAzNDEuMyA2Mi42YTYgNiAwIDAgMSA3IDBRNDAzLjYgOTQuNiA0NTguOSAxMjYuNGE1LjEgNS4xIDAgMCAxIDMuMSA1LjJjLS4yIDcuMS0uMyAxNC4yIDAgMjEuM2E1LjYgNS42IDAgMCAxLTMuNSA1LjhxLTUzLjQgMzAuNy0xMDYuNyA2MS41Yy0yNC4zIDE0LTQ4LjYgMjguMS03MyA0MmE2LjYgNi42IDAgMCAwLTMuOSA2LjdxLjIgMTAzLjQgLjEgMjA2LjdhMjIuOCAyMi44IDAgMCAwIDAgMi42IDMgMyAwIDAgMS0xLjggMy4zcS0xMC42IDYtMjEuMSAxMi4yYTMuMyAzLjMgMCAwIDEtMy44LS4xYy02LjItMy43LTEyLjUtNy4zLTE4LjgtMTAuOGEzLjMgMy4zIDAgMCAxLTItMy42IDE5LjYgMTkuNiAwIDAgMCAwLTIuMlYyNDEuOGMwLS45IDAtMS43IDAtMi42YTIuNSAyLjUgMCAwIDEgMS41LTIuN2MuOS0uNCAxLjctMSAyLjYtMS41cTc4LjEtNDUuMSAxNTYuMy05MC4yYzEuMS0uNiAyLjEtMS4zIDMuMi0xLjkgMC0xLjItMS0xLjQtMS43LTEuOC0xNC4xLTguMi0yOC4zLTE2LjMtNDIuNC0yNC42LTIuMS0xLjMtMy40LS41LTUuMSAuNXEtNTIuMiAzMC4xLTEwNC40IDYwLjNjLTE3LjggMTAuMy0zNS42IDIwLjYtNTMuNSAzMC44YTYgNiAwIDAgMC0zLjUgNi4xcS4xIDExNy42IC4xIDIzNS4ydjQuM2E0LjUgNC41IDAgMCAxLTMuNC0xLjJRMTA5LjQgNDEzLjQgNDEuNyAzNzQuM2E1LjMgNS4zIDAgMCAxLTMtNS4zcS4xLTExOC41IDAtMjM3YTUuOCA1LjggMCAwIDEgMy42LTUuOFExNDMuMiA2OCAyNDQuMiA5LjdBMTcuMyAxNy4zIDAgMCAwIDI0OS43IDZaIi8%2BPHBhdGggZD0iTTQ2MS41IDIxMS41YTEzLjEgMTMuMSAwIDAgMSAuNCA0LjZxMCA3Ni4yIC4xIDE1Mi40YTYuMSA2LjEgMCAwIDEtMy41IDYuMXEtNjYgMzcuOS0xMzIgNzYuMWE5LjkgOS45IDAgMCAxLTMuOSAxLjkgNS40IDUuNCAwIDAgMS0uNS0zLjRjMC0xNS43IC4xLTMxLjUtLjEtNDcuMmE1LjIgNS4yIDAgMCAxIDMuMS01LjJjMjguNi0xNi40IDU3LTMyLjkgODUuNy00OS4zYTYuNSA2LjUgMCAwIDAgMy44LTYuN2MtLjItMTQuNC0uMS0yOC43LS4xLTQzLjF2LTQuNGMtNC4zIDItNy44IDQuNC0xMS42IDYuNC0zLjkgMi4yLTcuOCA0LjUtMTEuNyA2LjdxLTUuNyAzLjMtMTEuMyA2LjYtNS44IDMuNC0xMS43IDYuNy01LjcgMy4zLTExLjMgNi42LTUuNyAzLjMtMTEuNCA2LjUtNS44IDMuNC0xMS43IDYuNy01LjYgMy4yLTExLjIgNi41YTUuNSA1LjUgMCAwIDEtLjYtMy42YzAtMTUuNyAuMS0zMS41LS4xLTQ3LjJhNS41IDUuNSAwIDAgMSAzLjMtNS41cTY2LTM4IDEzMi03Ni4xYzEuMy0uNyAyLjYtMS40IDQuMi0yLjNaIi8%2BPC9zdmc%2B)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2671E5?style=for-the-badge&logo=githubactions&logoColor=white)
![NVIDIA](https://img.shields.io/badge/NVIDIA_CUDA-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)

### Cloud Platforms
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge)
![Alibaba Cloud](https://img.shields.io/badge/Alibaba_Cloud-FF6A00?style=for-the-badge&logo=alibabacloud&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)

### Data Storage
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DD0031?style=for-the-badge&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![Amazon DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=neon&logoColor=black)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)

### Edge AI & IoT
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![ESP8266](https://img.shields.io/badge/ESP8266-000000?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT_(Mosquitto)-660066?style=for-the-badge&logo=eclipsemosquitto&logoColor=white)
![PlatformIO](https://img.shields.io/badge/PlatformIO-F5822A?style=for-the-badge&logo=platformio&logoColor=white)

<details>
<summary><b>Full-stack, DevOps & product tools</b> (click to expand)</summary>
<br>

**Backend**<br>
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-404D59?style=for-the-badge&logo=express&logoColor=61DAFB)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white)
![Deno](https://img.shields.io/badge/Deno-000000?style=for-the-badge&logo=deno&logoColor=white)
![Webhooks](https://img.shields.io/badge/Webhooks-C73A63?style=for-the-badge)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

**Frontend & Mobile**<br>
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-1C1E24?style=for-the-badge&logo=expo&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![Web3.js](https://img.shields.io/badge/Web3.js-F16822?style=for-the-badge&logo=web3dotjs&logoColor=white)

**DevOps, Testing & Networking**<br>
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=for-the-badge&logo=apache&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Bitbucket](https://img.shields.io/badge/Bitbucket-0052CC?style=for-the-badge&logo=bitbucket&logoColor=white)
![Sentry](https://img.shields.io/badge/Sentry-362D59?style=for-the-badge&logo=sentry&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Jasmine](https://img.shields.io/badge/Jasmine-8A4182?style=for-the-badge&logo=jasmine&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)
![Nodemon](https://img.shields.io/badge/Nodemon-323330?style=for-the-badge&logo=nodemon&logoColor=76D04B)
![Cisco](https://img.shields.io/badge/Cisco-049FD9?style=for-the-badge&logo=cisco&logoColor=white)
![Ubiquiti](https://img.shields.io/badge/Ubiquiti-0559C9?style=for-the-badge&logo=ubiquiti&logoColor=white)

**Product & Design**<br>
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Trello](https://img.shields.io/badge/Trello-026AA7?style=for-the-badge&logo=trello&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Adobe](https://img.shields.io/badge/Adobe-FF0000?style=for-the-badge)
![Framer](https://img.shields.io/badge/Framer-0055FF?style=for-the-badge&logo=framer&logoColor=white)
![Canva](https://img.shields.io/badge/Canva-00C4CC?style=for-the-badge)
![Proto.io](https://img.shields.io/badge/Proto.io-161637?style=for-the-badge)
![Meta](https://img.shields.io/badge/Meta-0467DF?style=for-the-badge&logo=meta&logoColor=white)

</details>

---

<h2><picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/headings/ghstats-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/headings/ghstats-light.svg">
  <img src="assets/headings/ghstats-light.svg" alt="GitHub Statistics" height="30">
</picture></h2>

### Contribution Activity
<!-- Contribution snake animation, generated by .github/workflows/snake.yml
     onto the `output` branch. Renders once that workflow has run at least once. -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BKerio/BKerio/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/BKerio/BKerio/output/github-contribution-grid-snake.svg">
    <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/BKerio/BKerio/output/github-contribution-grid-snake.svg" width="100%" />
  </picture>
</p>

### Coding Streak
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=BKerio&theme=github-dark-blue&hide_border=true">
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com?user=BKerio&theme=default&hide_border=true">
    <img alt="GitHub contribution streak" src="https://streak-stats.demolab.com?user=BKerio&theme=default&hide_border=true" width="100%" />
  </picture>
</p>

### Profile Overview
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=BKerio&theme=github_dark">
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=BKerio&theme=github">
    <img alt="GitHub profile details" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=BKerio&theme=github" width="100%" />
  </picture>
</p>

### Languages & Commits
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=BKerio&theme=github_dark">
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=BKerio&theme=github">
    <img alt="GitHub stats" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=BKerio&theme=github" width="32%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=BKerio&theme=github_dark">
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=BKerio&theme=github">
    <img alt="Most committed languages" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=BKerio&theme=github" width="32%" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=BKerio&theme=github_dark">
    <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=BKerio&theme=github">
    <img alt="Repositories per language" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=BKerio&theme=github" width="32%" />
  </picture>
</p>
