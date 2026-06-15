# 💱 Rate Bot AM

A Telegram bot that provides real-time currency exchange rates and precious metal prices in Armenian Dram (AMD).

The bot retrieves current exchange rates for major currencies and converts gold and silver spot prices into AMD using live market data.

## 📌 Features

* Real-time USD to AMD exchange rate
* Real-time EUR to AMD exchange rate
* Real-time RUB to AMD exchange rate
* Gold price in AMD
* Silver price in AMD
* Telegram command-based interface
* Docker support for deployment
* Suitable for AWS EC2 hosting

## 🚀 How It Works

The bot fetches data from external APIs:

* Exchange rates API for currency conversion
* Metals API for precious metal prices

After receiving the data, the bot converts all values into Armenian Dram (AMD) and sends the results directly to Telegram users.

## 📂 Project Structure

```text
rate_bot_am/
│
├── bot.py               # Main Telegram bot logic
├── Dockerfile           # Docker configuration
├── requirements.txt     # Python dependencies
├── .env                 # Telegram bot token
└── README.md
```

## 🛠 Technologies Used

* Python 3
* PyTelegramBotAPI
* Requests
* Python-dotenv
* Docker
* AWS EC2

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/TatevKeshish-Ghukasyan/-rate_bot_am.git
cd -rate_bot_am
```

### 2. Create Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Create Environment Variables

Create a `.env` file:

```env
TOKEN=your_telegram_bot_token
```

## ▶️ Running the Bot

```bash
python bot.py
```

The bot will start polling Telegram updates and respond to user commands.

## 🤖 Available Commands

### /start

Displays a welcome message.

### /rates

Returns:

* USD → AMD
* EUR → AMD
* RUB → AMD
* Gold → AMD
* Silver → AMD

Example:

```text
Փոխարժեքներ (AMD)

USD → 385.24 AMD
EUR → 421.18 AMD
RUB → 4.81 AMD

Մետաղներ

Gold → 842345.12 AMD
Silver → 9384.65 AMD
```

## 🐳 Docker Deployment

Build the Docker image:

```bash
docker build -t rate-bot .
```

Run the container:

```bash
docker run --env-file .env rate-bot
```

## ☁️ AWS EC2 Deployment

1. Launch an EC2 instance.
2. Install Docker.
3. Clone the repository.
4. Build the Docker image.
5. Run the container with the `.env` file containing the Telegram bot token.

The bot will continue running on the server and serve Telegram users 24/7.

## 🔒 Environment Variables

| Variable | Description            |
| -------- | ---------------------- |
| TOKEN    | Telegram Bot API token |

## 📈 Future Improvements

* Additional currencies
* Cryptocurrency exchange rates
* Historical exchange rate charts
* Daily notifications
* Inline keyboard menu
* Multi-language support

## 👩‍💻 Author

**Tatev Keshish-Ghukasyan**

GitHub Repository:

https://github.com/TatevKeshish-Ghukasyan/-rate_bot_am

## 📄 License

This project is intended for educational and learning purposes.
