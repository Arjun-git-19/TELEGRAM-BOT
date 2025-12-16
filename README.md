# TELEGRAM-BOT
MY FIRST TELEGRAM BOT


from telegram import Update
from telegram.ext import Application, ChatJoinRequestHandler, ContextTypes

BOT_TOKEN = "BOT TOKEN "

async def approve_request(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.chat_join_request.approve()

def main():
    app = Application.builder().token(BOT_TOKEN).build()
    app.add_handler(ChatJoinRequestHandler(approve_request))
    print("Bot is running...")
    app.run_polling()

if __name__ == "__main__":
    main()
