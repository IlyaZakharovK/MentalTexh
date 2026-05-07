# MentalTech / Q-bot

Q-bot is a mental health assistant ecosystem built around a Telegram bot, a backend API, and a web frontend.  
The system helps collect interview responses, estimate anxiety and depression questionnaire scores, and present results in a convenient form for further analysis.

## Repository Structure

The project is split by branches:

- `main` - repository overview and shared metadata.
- `telegram` - Telegram bot, voice/text interview flow, webhook integration.
- `backend` - API and data processing for analyses, users, and client records.
- `frontend` - web interface for authentication, clients, and analysis review.

## What the Project Does

- Conducts interview sessions in Telegram (text and voice).
- Transcribes voice messages and sends interview context to AI processing.
- Extracts GAD-7 and PHQ-9 style answers from generated output.
- Calculates totals and classification levels for anxiety and depression.
- Stores and serves results for further usage in UI and workflows.

## Technology Stack

- Python (FastAPI, aiogram, data processing utilities)
- JavaScript/React (web frontend)
- PostgreSQL (backend persistence)
- Firebase (Telegram session data)
- External AI model integration (Gemini/OpenAI-compatible workflows)

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/MentalTech/Q-bot.git
   cd Q-bot
   ```
2. Choose the target branch depending on what you want to run:
   ```bash
   git checkout telegram
   # or: backend / frontend
   ```
3. Install dependencies for the selected branch:
   - Python branches (`telegram`, `backend`):
     ```bash
     pip install -r requirements.txt
     ```
   - Frontend branch (`frontend`):
     ```bash
     npm install
     ```
4. Run the service:
   - Telegram bot/webhook app:
     ```bash
     python main.py
     ```
   - Backend API:
     ```bash
     python run.py
     ```
   - Frontend app:
     ```bash
     npm start
     ```

## Environment Variables

Each branch uses its own set of environment variables (tokens, DB credentials, API keys, Firebase secrets, webhook URL).  
Create a `.env` file in the branch root and provide required values before running the service.

## Contributing

Contributions are welcome.  
If you find a bug or have an improvement idea, open an issue or submit a pull request.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
