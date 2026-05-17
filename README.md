#!/bin/bash

# Tele Cash Bot 🎡
# A Telegram Bot with Fortune Wheel Web App

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-3.0-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 📋 Features

✅ **Telegram Bot** with inline commands
- `/start` - Initialize game with referral support
- `/help` - Show help message
- `/referral` - Display referral link
- `/history` - View spin history
- `/admin` - Admin panel (admin only)

✅ **Fortune Wheel Web App**
- Modern HTML5/CSS3 design
- Orange & Dark theme
- Smooth animations
- Real-time spin counter
- Prize tracking

✅ **Database System**
- SQLite for persistent data
- User profiles and statistics
- Spin history tracking
- Referral management

✅ **Referral System**
- Unique referral codes
- Invite tracking
- Bonus spins for referrer

✅ **Admin Panel**
- User management
- Balance control
- Spin adjustment
- Game statistics

✅ **24/7 Deployment Ready**
- Flask + Gunicorn
- Compatible with Railway, Render, Heroku

## 🚀 Quick Start

### Prerequisites
- Python 3.8+
- Telegram account with bot token

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/mohammed1AOS123/tele-cash-bot.git
cd tele-cash-bot
```

2. **Create virtual environment**
```bash
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
# or
venv\Scripts\activate  # Windows
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Configure environment**
```bash
cp .env.example .env
```
Edit `.env` with your configuration:
```env
BOT_TOKEN=your_bot_token_here
ADMIN_ID=your_telegram_id
WEB_APP_URL=https://your-domain.com
```

5. **Run locally**
```bash
bash run.sh
```

## 📦 Project Structure

```
tele-cash-bot/
├── bot.py                 # Telegram bot main file
├── app.py                 # Flask web app
├── database.py            # Database operations
├── requirements.txt       # Python dependencies
├── Procfile              # Deployment configuration
├── run.sh                # Local run script
├── .env.example          # Environment template
├── .gitignore            # Git ignore rules
├── README.md             # This file
└── templates/
    └── index.html        # Web app UI
```

## 🎮 How to Play

1. **Start the bot** - Send `/start` to the bot
2. **Get referral link** - Use `/referral` to get your unique link
3. **Invite friends** - Share your link and get spins when they join
4. **Spin the wheel** - Click the Web App button to open the fortune wheel
5. **Win prizes** - Land on prizes to earn balance

### Wheel Configuration
- **Prizes**: 10, 20, 50, 100, 200, 5 points
- **Try Again**: 70% probability (no prize)
- **New users**: Start with 1 free spin
- **Referral bonus**: +1 spin per person invited

## 🛠 API Endpoints

### Get User Data
```
GET /api/user?user_id=123
```
Returns: User balance, spins, referral stats

### Process Spin
```
POST /api/spin
Body: { "user_id": 123 }
```
Returns: Prize result and updated balance

### Get History
```
GET /api/history?user_id=123&limit=20
```
Returns: List of recent spin results

### Get Leaderboard
```
GET /api/leaderboard
```
Returns: Top 10 users by balance

### Health Check
```
GET /health
```
Returns: Server status

## 🔐 Admin Commands

Access the admin panel:
```
/admin
```

Available functions:
- 📊 View game statistics
- 👥 Browse user list
- 💰 Adjust user balances
- 🎡 Manage user spins

## 🚀 Deployment

### Deploy to Railway

1. Fork the repository
2. Connect your GitHub account to Railway
3. Create new project and select your fork
4. Add environment variables in Railway dashboard:
   - `BOT_TOKEN`
   - `ADMIN_ID`
   - `WEB_APP_URL`
5. Deploy!

### Deploy to Render

1. Fork the repository
2. Create new Web Service on Render
3. Connect your GitHub fork
4. Set build command: `pip install -r requirements.txt`
5. Set start command: `gunicorn app:app`
6. Add environment variables
7. Deploy!

### Deploy to Heroku

1. Install Heroku CLI
2. Create new app: `heroku create your-app-name`
3. Set environment variables:
   ```bash
   heroku config:set BOT_TOKEN=your_token
   heroku config:set ADMIN_ID=your_id
   heroku config:set WEB_APP_URL=https://your-app.herokuapp.com
   ```
4. Deploy: `git push heroku main`

## 📊 Database Schema

### Users Table
```sql
- user_id (Primary Key)
- username
- balance
- spins
- referral_code (Unique)
- referrer_id (Foreign Key)
- referral_count
- referral_spins
- created_at
- updated_at
```

### Spin History Table
```sql
- id (Primary Key)
- user_id (Foreign Key)
- prize
- amount
- created_at
```

### Referrals Table
```sql
- id (Primary Key)
- referrer_id
- referred_id
- created_at
```

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## ⚠️ Disclaimer

This bot is for educational purposes. Make sure to:
- Follow Telegram's terms of service
- Use legitimate payment methods for withdrawals
- Keep your bot token secure
- Comply with local laws regarding gaming/gambling

## 🆘 Troubleshooting

### Bot not responding
- Check if bot token is correct
- Ensure internet connection
- Check server logs for errors

### Web app not loading
- Verify `WEB_APP_URL` is correct
- Check HTTPS is enabled
- Clear browser cache

### Database errors
- Ensure write permissions on directory
- Check disk space
- Delete corrupted `.db` file to reinitialize

## 📞 Support

For issues and feature requests, please open an issue on GitHub.

## 🎯 Roadmap

- [ ] Payment integration
- [ ] Multiplayer mode
- [ ] Achievements system
- [ ] Daily challenges
- [ ] Mobile app
- [ ] Analytics dashboard

---

Made with ❤️ by Mohammed AOS123
