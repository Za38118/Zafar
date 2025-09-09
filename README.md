# Zafar
import telebot import openai import os  # 🔑 Токенлар ва API калитларини .env орқали оламиз BOT_TOKEN = os.getenv("BOT_TOKEN") OPENAI_API_KEY = os.getenv("OPENAI_API_KEY")  bot = telebot.TeleBot(BOT_TOKEN) openai.api_key = OPENAI_API_KEY  # 🔎 ChatGPT жавоб генерация қилиш функцияси def generate_response(user_text: str) -> str:     try:         com
