# 🏗️ AI 影片分析助理 - LLM Chatbox

這是一個結合 **Flask** 與 **Google Gemini 2.0 Flash** 的 Web 應用程式，專為分析影片內容而設計。

## 🌟 核心功能
* **影片上傳與處理**：支持 mp4, avi 等格式，自動上傳至 Google Cloud 進行分析。
* **多模態對話**：使用者可以直接針對影片內容提問，AI 會根據視覺畫面回答問題。
* **工程專業應用**：可應用於土木工地巡檢、施工安全分析等專業領域。

## 🛠️ 技術棧
- 後端框架: Flask
- AI 模型: Google Gemini API (google-genai)
- 前端: HTML/CSS/JS

## 🚀 快速啟動
1. 複製專案: `git clone https://github.com/thv03/LLM_Chatbox_Project.git`
2. 安裝套件: `pip install -r requirements.txt`
3. 配置 API: 在 `config.ini` 中填入你的 Gemini API KEY。
4. 啟動伺服器: `python app.py`
