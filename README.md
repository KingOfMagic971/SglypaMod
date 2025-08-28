# SglypaMod
Модуль заменяющий бота сглыпа.
# -*- coding: utf-8 -*-
# meta developer: @Rezoxss
# scope: hikka_only

from .. import loader, utils
import logging
import random
import re
from collections import deque

logger = logging.getLogger(__name__)

@loader.tds
class SglypaMod(loader.Module):
    """Улучшенный модуль для генерации сглып с рандомными словами и историей чата"""
    
    strings = {
        "name": "SglypaPro",
        "on": "✅ Режим сглыпы включен! Теперь я буду отвечать сглыпами",
        "off": "❌ Режим сглыпы выключен",
        "already_on": "⚠️ Режим сглыпы уже включен",
        "already_off": "⚠️ Режим сглыпы уже выключен",
        "error": "🚫 Произошла ошибка",
        "history_cleared": "🗑️ История чата очищена",
        "stats": "📊 Статистика: {} сообщений в истории"
    }

    def __init__(self):
        self.config = loader.ModuleConfig(
            loader.ConfigValue(
                "auto_reply",
                True,
                "Автоматически отвечать на сообщения",
                validator=loader.validators.Boolean()
            ),
            loader.ConfigValue(
                "reply_probability",
                25,
                "Вероятность ответа в %",
                validator=loader.validators.Integer(minimum=1, maximum=100)
            ),
            loader.ConfigValue(
                "use_chat_history",
                True,
                "Использовать слова из истории чата",
                validator=loader.validators.Boolean()
            ),
            loader.ConfigValue(
                "history_size",
                100,
                "Размер истории сообщений",
                validator=loader.validators.Integer(minimum=10, maximum=1000)
            ),
            loader.ConfigValue(
                "random_word_chance",
                60,
                "Шанс использования случайного слова вместо из истории (%)",
                validator=loader.validators.Integer(minimum=0, maximum=100)
            )
        )
        self.active = False
        self.chat_history = {}  # chat_id: deque of messages
        self.random_words = self.load_random_words()

    def load_random_words(self):
        """Загрузка базы случайных слов"""
        return [
            # Существительные
            "кошка", "собака", "птица", "рыба", "мышь", "хомяк", "кролик", 
            "черепаха", "лягушка", "бегемот", "носорог", "слон", "жираф",
            "помидор", "огурец", "картошка", "морковка", "капуста", "яблоко",
            "груша", "апельсин", "банан", "клубника", "малина", "вишня",
            "стол", "стул", "кровать", "шкаф", "полка", "лампа", "окно",
            "дверь", "компьютер", "телефон", "книга", "тетрадь", "ручка",
            
            # Прилагательные
            "красный", "синий", "зеленый", "желтый", "оранжевый", "фиолетовый",
            "розовый", "коричневый", "черный", "белый", "серый", "голубой",
            "большой", "маленький", "огромный", "крошечный", "высокий", "низкий",
            "толстый", "тонкий", "пушистый", "гладкий", "шершавый", "мокрый",
            "сухой", "горячий", "холодный", "теплый", "прохладный", "свежий",
            
            # Глаголы
            "бежит", "летит", "плывет", "ползет", "прыгает", "скачет",
            "сидит", "стоит", "лежит", "висит", "растет", "цветет",
            "падает", "поднимается", "вращается", "качается", "блестит",
            "шумит", "молчит", "поет", "говорит", "кричит", "шепчет",
            
            # Наречия и прочее
            "быстро", "медленно", "тихо", "громко", "высоко", "низко",
            "далеко", "близко", "влево", "вправо", "вверх", "вниз",
            "сегодня", "вчера", "завтра", "утром", "вечером", "ночью",
            "всегда", "никогда", "иногда", "часто", "редко", "вместе"
        ]

    async def client_ready(self, client, db):
        self._client = client

    def add_to_history(self, chat_id, text):
        """Добавление сообщения в историю чата"""
        if chat_id not in self.chat_history:
            self.chat_history[chat_id] = deque(maxlen=self.config["history_size"])
        
        # Очищаем текст от команд и лишних символов
        clean_text = re.sub(r'^[\.\!].*?(\s|$)', '', text.strip())
        if clean_text and len(clean_text) > 2:
            words = clean_text.split()
            for word in words:
                if len(word) > 2 and not word.startswith(('http', '@')):
                    self.chat_history[chat_id].append(word.lower())

    def get_random_word(self):
        """Получение случайного слова из базы"""
        return random.choice(self.random_words)

    def get_word_from_history(self, chat_id):
        """Получение слова из истории чата"""
        if chat_id in self.chat_history and self.chat_history[chat_id]:
            return random.choice(list(self.chat_history[chat_id]))
        return None

    def generate_advanced_sglypa(self, chat_id=None):
        """Улучшенная генерация сглыпы с использованием истории чата"""
        patterns = [
            "А вот и {} {}",
            "И тут {} {}",
            "Внезапно {} {}",
            "Неожиданно {} {}",
            "Как же {} {}",
            "Ох уж эта {} {}",
            "Что за {} {}",
            "Эта {} {}",
            "Моя {} {}",
            "Твоя {} {}",
            "Наша {} {}",
            "{} {} прямо сейчас",
            "{} {} снова",
            "{} {} опять",
            "Посмотрите, {} {}",
            "Кажется, {} {}",
            "Наверное, {} {}",
            "Возможно, {} {}",
            "{} {} в чате",
            "{} {} здесь"
        ]

        # Выбираем случайное слово
        if (chat_id and random.randint(1, 100) <= self.config["random_word_chance"] and
            self.config["use_chat_history"]):
            history_word = self.get_word_from_history(chat_id)
            word1 = history_word if history_word else self.get_random_word()
        else:
            word1 = self.get_random_word()

        word2 = self.get_random_word()

        pattern = random.choice(patterns)
        return pattern.format(word1, word2)

    @loader.command()
    async def sglypa(self, message):
        """Включить/выключить режим или сгенерировать сглыпу"""
        args = utils.get_args_raw(message)
        chat_id = utils.get_chat_id(message)
        
        if not args:
            sglypa_text = self.generate_advanced_sglypa(chat_id)
            await utils.answer(message, sglypa_text)
            return
            
        if args.lower() == "on":
            if self.active:
                await utils.answer(message, self.strings("already_on"))
            else:
                self.active = True
                await utils.answer(message, self.strings("on"))
                
        elif args.lower() == "off":
            if not self.active:
                await utils.answer(message, self.strings("already_off"))
            else:
                self.active = False
                await utils.answer(message, self.strings("off"))
                
        elif args.lower() == "clear":
            if chat_id in self.chat_history:
                self.chat_history[chat_id].clear()
            await utils.answer(message, self.strings("history_cleared"))
            
        elif args.lower() == "stats":
            count = len(self.chat_history.get(chat_id, []))
            await utils.answer(message, self.strings("stats").format(count))
            
        else:
            sglypa_text = self.generate_advanced_sglypa(chat_id)
            await utils.answer(message, sglypa_text)

    @loader.watcher()
    async def watcher(self, message):
        """Отслеживание сообщений для автоматических ответов"""
        if not self.active or not self.config["auto_reply"]:
            return
            
        chat_id = utils.get_chat_id(message)
        if not message.text or not message.out:
            return
            
        # Проверяем вероятность ответа
        if random.randint(1, 100) > self.config["reply_probability"]:
            return
            
        # Добавляем сообщение в историю
        self.add_to_history(chat_id, message.text)
        
        # Генерируем и отправляем сглыпу
        try:
            sglypa_text = self.generate_advanced_sglypa(chat_id)
            await message.reply(sglypa_text)
        except Exception as e:
            logger.error(f"Error in sglypa watcher: {e}")

    async def on_unload(self):
        """Очистка при выгрузке модуля"""
        self.chat_history.clear()