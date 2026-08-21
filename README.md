#!/usr/bin/env python3
# -*- coding: utf-8 -*-

from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup, ForceReply
from telegram.ext import Application, CommandHandler, MessageHandler, filters, CallbackQueryHandler, ConversationHandler, ContextTypes
import random
import re
from datetime import datetime, timedelta

# Token
TOKEN = "8781377648:AAGDc5Za-z3pdi5zEOt1QYVjMIk9F5PuPIk"

# Oyun durumları
KELIME_ANLATMA, BOSLUK_DOLDURMA, KELIME_SARMALI, HIZLI_MATEMATIK, SAYI_OYUNU = range(5)
FARK_BULMACA, SIFRE_KIRMA, BILGI_OYUNU, BAYRAK_OYUNU, KELIME_ZINCIRI = range(5, 10)
BASKENT_TAHCIN, PLAKA_OYUNU, BUL_BAKALIM, PI_OYUNU, XO_OYUNU = range(10, 15)
SUDOKU, DOGRULUK_CESARET, BUTON_OYUNU, DUELLO, HAFIZA_SIMSEK = range(15, 20)
CASUS_KIM, SICAK_SOGUK, ESER_YAZAR, EMOJI_BILMECE, DOGRU_YANLIS = range(20, 25)

# Oyun verileri
user_games = {}

# Kelime anlatma kelimeleri
KELIMELER = {
    "telefon": ["aramak", "çalmak", "mesaj", "tuş", "ekran"],
    "araba": ["tekerlek", "direksiyon", "benzin", "hız", "trafik"],
    "kitap": ["sayfa", "yazar", "okumak", "kütüphane", "roman"],
    "bilgisayar": ["klavye", "fare", "ekran", "yazılım", "internet"],
    "deniz": ["dalga", "balık", "mavi", "kumsal", "gemi"]
}

# Boşluk doldurma
BOSLUK_KELIMELER = [
    {"kelime": "P_T_N", "cevap": "PATEN"},
    {"kelime": "K_L_M", "cevap": "KALEM"},
    {"kelime": "S_CH", "cevap": "SİLAH"},
    {"kelime": "K_T_P", "cevap": "KİTAP"},
    {"kelime": "T_L_F_N", "cevap": "TELEFON"}
]

# Matematik soruları
MATEMATIK_SORULAR = [
    {"soru": "15 + 27 = ?", "cevap": "42"},
    {"soru": "8 x 7 = ?", "cevap": "56"},
    {"soru": "100 - 45 = ?", "cevap": "55"},
    {"soru": "144 / 12 = ?", "cevap": "12"},
    {"soru": "2³ + 5² = ?", "cevap": "33"}
]

# Bilgi soruları
BILGI_SORULARI = [
    {"soru": "Türkiye'nin başkenti neresidir?", "cevap": "ankara", "secenekler": ["İstanbul", "Ankara", "İzmir", "Bursa"]},
    {"soru": "Bir yıl kaç gündür?", "cevap": "365", "secenekler": ["360", "365", "366", "355"]},
    {"soru": "En büyük gezegen hangisidir?", "cevap": "jüpiter", "secenekler": ["Mars", "Jüpiter", "Satürn", "Dünya"]},
    {"soru": "Su hangi derecede kaynar?", "cevap": "100", "secenekler": ["90", "100", "110", "120"]}
]

# Başkentler
BASKENTLER = {
    "Türkiye": "ankara",
    "Fransa": "paris",
    "Almanya": "berlin",
    "İngiltere": "londra",
    "İtalya": "roma",
    "İspanya": "madrid",
    "Rusya": "moskova",
    "Japonya": "tokyo",
    "Çin": "pekin",
    "ABD": "washington"
}

# Plakalar
PLAKALAR = {
    "istanbul": "34",
    "ankara": "06",
    "izmir": "35",
    "bursa": "16",
    "antalya": "07",
    "adana": "01",
    "konya": "42",
    "gaziantep": "27"
}

# Bayraklar (ülke isimleri)
BAYRAKLAR = [
    {"ulke": "Türkiye", "emoji": "🇹🇷"},
    {"ulke": "Almanya", "emoji": "🇪"},
    {"ulke": "Fransa", "emoji": "🇫🇷"},
    {"ulke": "İtalya", "emoji": "🇮🇹"},
    {"ulke": "İspanya", "emoji": "🇪🇸"},
    {"ulke": "İngiltere", "emoji": "🇬🇧"},
    {"ulke": "Japonya", "emoji": "🇯🇵"},
    {"ulke": "Brezilya", "emoji": "🇧🇷"}
]

# Emoji bilmeceler
EMOJI_BILMECELER = [
    {"emoji": "🚗💨", "cevap": "araba"},
    {"emoji": "📱", "cevap": "telefon"},
    {"emoji": "🐶🏠", "cevap": "köpek"},
    {"emoji": "☀️🌊", "cevap": "deniz"},
    {"emoji": "🎓", "cevap": "okul"}
]

# Doğruluk cesaret soruları
DOGRULUK_SORULARI = [
    "En son ne zaman yalan söyledin?",
    "En büyük korkun nedir?",
    "Çocukken yaptığın en kötü şey ne?",
    "Kimden hoşlanıyorsun?"
]

CESARET_SORULARI = [
    "Bir şarkı söyle",
    "10 şınav çek",
    "Komik bir dans yap",
    "Bir taklit yap"
]

# Eser-Yazar
ESER_YAZAR = {
    "Nutuk": "Mustafa Kemal Atatürk",
    "Simyacı": "Paulo Coelho",
    "Suç ve Ceza": "Dostoyevski",
    "1984": "George Orwell",
    "Harry Potter": "J.K. Rowling"
}

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Ana menü"""
    keyboard = [
        [InlineKeyboardButton("📝 Kelime Anlatma", callback_data="kelime_anlatma"),
         InlineKeyboardButton("🔤 Boşluk Doldurma", callback_data="bosluk_doldurma")],
        [InlineKeyboardButton("🌀 Kelime Sarmalı", callback_data="kelime_sarmali"),
         InlineKeyboardButton("⚡ Hızlı Matematik", callback_data="hizli_matematik")],
        [InlineKeyboardButton("🔢 Sayı Oyunu", callback_data="sayi_oyunu"),
         InlineKeyboardButton("🔍 Fark Bulmaca", callback_data="fark_bulmaca")],
        [InlineKeyboardButton("🔐 Şifre Kırma", callback_data="sifre_kirma"),
         InlineKeyboardButton("❓ Bilgi Oyunu", callback_data="bilgi_oyunu")],
        [InlineKeyboardButton("️ Bayrak Oyunu", callback_data="bayrak_oyunu"),
         InlineKeyboardButton("🔗 Kelime Zinciri", callback_data="kelime_zinciri")],
        [InlineKeyboardButton("🌍 Başkent Tahmin", callback_data="baskent_tahmin"),
         InlineKeyboardButton("🚗 Plaka Oyunu", callback_data="plaka_oyunu")],
        [InlineKeyboardButton("💡 Bul Bakalım", callback_data="bul_bakalim"),
         InlineKeyboardButton(" Pi", callback_data="pi_oyunu")],
        [InlineKeyboardButton(" XO (Tic-Tac-Toe)", callback_data="xo_oyunu"),
         InlineKeyboardButton("🧩 Sudoku", callback_data="sudoku")],
        [InlineKeyboardButton("✅ Doğruluk/Cesaret", callback_data="dogruluk_cesaret"),
         InlineKeyboardButton("🔘 Buton Oyunu", callback_data="buton_oyunu")],
        [InlineKeyboardButton("⚔️ Düello", callback_data="duello"),
         InlineKeyboardButton("🧠 Hafıza Şimşek", callback_data="hafiza_simsek")],
        [InlineKeyboardButton("🕵️ Casus Kim?", callback_data="casus_kim"),
         InlineKeyboardButton("🌡️ Sıcak Soğuk", callback_data="sicak_soguk")],
        [InlineKeyboardButton("📖 Eser Yazar", callback_data="eser_yazar"),
         InlineKeyboardButton("😊 Emoji Bilmece", callback_data="emoji_bilmece")],
        [InlineKeyboardButton("✅❌ Doğru Yanlış", callback_data="dogru_yanlis")]
    ]
    
    reply_markup = InlineKeyboardMarkup(keyboard)
    
    await update.message.reply_text(
        "🎮 **OYUN BOTUNA HOŞ GELDİNİZ!** 🎮\n\n"
        "Aşağıdaki butonlardan birini seçerek oyuna başlayabilirsiniz:\n\n"
        "🎯 Her oyun için komutlar:\n"
        "/stop - Oyunu durdur\n"
        "/menu - Ana menüye dön\n"
        "/help - Yardım",
        reply_markup=reply_markup,
        parse_mode='Markdown'
    )

async def button_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Buton tıklamalarını işle"""
    query = update.callback_query
    await query.answer()
    
    game = query.data
    user_id = query.from_user.id
    
    if game == "kelime_anlatma":
        await kelime_anlatma_basla(update, context)
    elif game == "bosluk_doldurma":
        await bosluk_doldurma_basla(update, context)
    elif game == "kelime_sarmali":
        await kelime_sarmali_basla(update, context)
    elif game == "hizli_matematik":
        await hizli_matematik_basla(update, context)
    elif game == "sayi_oyunu":
        await sayi_oyunu_basla(update, context)
    elif game == "fark_bulmaca":
        await fark_bulmaca_basla(update, context)
    elif game == "sifre_kirma":
        await sifre_kirma_basla(update, context)
    elif game == "bilgi_oyunu":
        await bilgi_oyunu_basla(update, context)
    elif game == "bayrak_oyunu":
        await bayrak_oyunu_basla(update, context)
    elif game == "kelime_zinciri":
        await kelime_zinciri_basla(update, context)
    elif game == "baskent_tahmin":
        await baskent_tahmin_basla(update, context)
    elif game == "plaka_oyunu":
        await plaka_oyunu_basla(update, context)
    elif game == "bul_bakalim":
        await bul_bakalim_basla(update, context)
    elif game == "pi_oyunu":
        await pi_oyunu_basla(update, context)
    elif game == "xo_oyunu":
        await xo_oyunu_basla(update, context)
    elif game == "sudoku":
        await sudoku_basla(update, context)
    elif game == "dogruluk_cesaret":
        await dogruluk_cesaret_basla(update, context)
    elif game == "buton_oyunu":
        await buton_oyunu_basla(update, context)
    elif game == "duello":
        await duello_basla(update, context)
    elif game == "hafiza_simsek":
        await hafiza_simsek_basla(update, context)
    elif game == "casus_kim":
        await casus_kim_basla(update, context)
    elif game == "sicak_soguk":
        await sicak_soguk_basla(update, context)
    elif game == "eser_yazar":
        await eser_yazar_basla(update, context)
    elif game == "emoji_bilmece":
        await emoji_bilmece_basla(update, context)
    elif game == "dogru_yanlis":
        await dogru_yanlis_basla(update, context)

# OYUN FONKSİYONLARI

async def kelime_anlatma_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Kelime anlatma oyunu"""
    kelime = random.choice(list(KELIMELER.keys()))
    user_games[update.effective_user.id] = {
        "game": "kelime_anlatma",
        "kelime": kelime,
        "ipucu_index": 0
    }
    
    await update.callback_query.message.reply_text(
        f"🎮 **KELİME ANLATMA**\n\n"
        f"İpucu 1: {KELIMELER[kelime][0]}\n\n"
        f"Kelimeyi tahmin et! (/ipucu - yeni ipucu, /stop - durdur)",
        parse_mode='Markdown'
    )

async def kelime_anlatma_tahmin(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if user_id not in user_games or user_games[user_id]["game"] != "kelime_anlatma":
        return
    
    tahmin = update.message.text.lower()
    dogru_kelime = user_games[user_id]["kelime"]
    
    if tahmin == dogru_kelime:
        await update.message.reply_text(f"🎉 **TEBRİKLER!** Doğru cevap: {dogru_kelime.upper()}")
        del user_games[user_id]
    else:
        await update.message.reply_text("❌ Yanlış! Yeni ipucu için /ipucu yaz.")

async def bosluk_doldurma_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    soru = random.choice(BOSLUK_KELIMELER)
    user_games[update.effective_user.id] = {
        "game": "bosluk_doldurma",
        "soru": soru
    }
    
    await update.callback_query.message.reply_text(
        f"🔤 **BOŞLUK DOLDURMA**\n\n"
        f"Kelime: {soru['kelime']}\n\n"
        f"Eksik harfleri tamamla! (/stop - durdur)",
        parse_mode='Markdown'
    )

async def bosluk_doldurma_cevap(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if user_id not in user_games or user_games[user_id]["game"] != "bosluk_doldurma":
        return
    
    cevap = update.message.text.upper()
    dogru = user_games[user_id]["soru"]["cevap"]
    
    if cevap == dogru:
        await update.message.reply_text(f"✅ **DOĞRU!** Cevap: {dogru}")
        del user_games[user_id]
    else:
        await update.message.reply_text(f"❌ Yanlış! Doğru cevap: {dogru}")
        del user_games[user_id]

async def kelime_sarmali_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    kelimeler = ["elma", "armut", "portakal", "karpuz", "çilek"]
    random.shuffle(kelimeler)
    user_games[update.effective_user.id] = {
        "game": "kelime_sarmali",
        "kelimeler": kelimeler,
        "index": 0
    }
    
    await update.callback_query.message.reply_text(
        f"🌀 **KELİME SARMALI**\n\n"
        f"İlk kelime: {kelimeler[0].upper()}\n"
        f"Son harfi '{kelimeler[0][-1].upper()}' ile başlayan bir meyve söyle!\n\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def kelime_sarmali_devam(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if user_id not in user_games or user_games[user_id]["game"] != "kelime_sarmali":
        return
    
    gelen_kelime = update.message.text.lower()
    son_kelime = user_games[user_id]["kelimeler"][user_games[user_id]["index"]]
    
    if gelen_kelime and gelen_kelime[0] == son_kelime[-1]:
        user_games[user_id]["index"] += 1
        if user_games[user_id]["index"] < len(user_games[user_id]["kelimeler"]):
            yeni_kelime = user_games[user_id]["kelimeler"][user_games[user_id]["index"]]
            await update.message.reply_text(
                f"✅ Doğru! Şimdi '{yeni_kelime[-1].upper()}' ile başlayan bir kelime söyle!"
            )
        else:
            await update.message.reply_text("🎉 Tebrikler! Tüm kelimeleri tamamladın!")
            del user_games[user_id]
    else:
        await update.message.reply_text(f"❌ '{son_kelime[-1].upper()}' harfi ile başlamalı!")

async def hizli_matematik_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    soru = random.choice(MATEMATIK_SORULAR)
    user_games[update.effective_user.id] = {
        "game": "hizli_matematik",
        "soru": soru,
        "baslangic": datetime.now()
    }
    
    await update.callback_query.message.reply_text(
        f" **HIZLI MATEMATİK**\n\n"
        f"Soru: {soru['soru']}\n\n"
        f"Hızlı ol! (/stop - durdur)",
        parse_mode='Markdown'
    )

async def hizli_matematik_cevap(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if user_id not in user_games or user_games[user_id]["game"] != "hizli_matematik":
        return
    
    cevap = update.message.text.strip()
    dogru = user_games[user_id]["soru"]["cevap"]
    sure = (datetime.now() - user_games[user_id]["baslangic"]).total_seconds()
    
    if cevap == dogru:
        await update.message.reply_text(
            f"✅ **DOĞRU!**\n"
            f"Süre: {sure:.1f} saniye\n"
            f"Cevap: {dogru}"
        )
        del user_games[user_id]
    else:
        await update.message.reply_text(f"❌ Yanlış! Doğru cevap: {dogru}")
        del user_games[user_id]

async def sayi_oyunu_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    sayi = random.randint(1, 100)
    user_games[update.effective_user.id] = {
        "game": "sayi_oyunu",
        "sayi": sayi,
        "hak": 7
    }
    
    await update.callback_query.message.reply_text(
        f"🔢 **SAYI OYUNU**\n\n"
        f"1-100 arasında bir sayı tuttum.\n"
        f"Hakkın: 7\n\n"
        f"Tahminini yaz! (/stop - durdur)",
        parse_mode='Markdown'
    )

async def sayi_oyunu_tahmin(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if user_id not in user_games or user_games[user_id]["game"] != "sayi_oyunu":
        return
    
    try:
        tahmin = int(update.message.text)
        dogru_sayi = user_games[user_id]["sayi"]
        user_games[user_id]["hak"] -= 1
        
        if tahmin == dogru_sayi:
            await update.message.reply_text(f"🎉 **TEBRİKLER!** Doğru sayı: {dogru_sayi}")
            del user_games[user_id]
        elif tahmin < dogru_sayi:
            kalan = user_games[user_id]["hak"]
            if kalan > 0:
                await update.message.reply_text(f"📈 Daha büyük! Kalan hak: {kalan}")
            else:
                await update.message.reply_text(f" Hak bitti! Sayı: {dogru_sayi}")
                del user_games[user_id]
        else:
            kalan = user_games[user_id]["hak"]
            if kalan > 0:
                await update.message.reply_text(f"📉 Daha küçük! Kalan hak: {kalan}")
            else:
                await update.message.reply_text(f"❌ Hak bitti! Sayı: {dogru_sayi}")
                del user_games[user_id]
    except ValueError:
        await update.message.reply_text("Lütfen bir sayı gir!")

async def fark_bulmaca_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    farklar = [
        {"metin": "Elma 🍎 vs Portakal 🍊", "fark": "renk, tat, kabuk"},
        {"metin": "Kedi  vs Köpek 🐶", "fark": "ses, davranış, boyut"},
        {"metin": "Gündüz ☀️ vs Gece 🌙", "fark": "ışık, zaman, aktivite"}
    ]
    soru = random.choice(farklar)
    user_games[update.effective_user.id] = {
        "game": "fark_bulmaca",
        "soru": soru
    }
    
    await update.callback_query.message.reply_text(
        f"🔍 **FARK BULMACA**\n\n"
        f"{soru['metin']}\n\n"
        f"Arasındaki 3 farkı yaz!\n"
        f"(/ipucu - ipucu, /stop - durdur)",
        parse_mode='Markdown'
    )

async def sifre_kirma_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    sifreler = [
        {"sifreli": "NBYB", "cevap": "MAYA"},
        {"sifreli": "EFMF", "cevap": "DELE"},
        {"sifreli": "TBCF", "cevap": "SABE"}
    ]
    soru = random.choice(sifreler)
    user_games[update.effective_user.id] = {
        "game": "sifre_kirma",
        "soru": soru
    }
    
    await update.callback_query.message.reply_text(
        f" **ŞİFRE KIRMA**\n\n"
        f"Şifreli: {soru['sifreli']}\n"
        f"(Her harf bir önceki harfin alfabedeki karşılığı)\n\n"
        f"Çöz: (/stop - durdur)",
        parse_mode='Markdown'
    )

async def bilgi_oyunu_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    soru = random.choice(BILGI_SORULARI)
    user_games[update.effective_user.id] = {
        "game": "bilgi_oyunu",
        "soru": soru
    }
    
    keyboard = [[InlineKeyboardButton(secenek, callback_data=f"bilgi_{i}")] 
                for i, secenek in enumerate(soru["secenekler"])]
    reply_markup = InlineKeyboardMarkup(keyboard)
    
    await update.callback_query.message.reply_text(
        f"❓ **BİLGİ OYUNU**\n\n"
        f"{soru['soru']}\n\n"
        f"Doğru cevabı seç!",
        reply_markup=reply_markup,
        parse_mode='Markdown'
    )

async def bayrak_oyunu_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    bayrak = random.choice(BAYRAKLAR)
    user_games[update.effective_user.id] = {
        "game": "bayrak_oyunu",
        "bayrak": bayrak
    }
    
    await update.callback_query.message.reply_text(
        f"️ **BAYRAK OYUNU**\n\n"
        f"Bayrak: {bayrak['emoji']}\n\n"
        f"Bu hangi ülkenin bayrağı?\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def kelime_zinciri_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    baslangic = random.choice(["elma", "armut", "kitap", "masa"])
    user_games[update.effective_user.id] = {
        "game": "kelime_zinciri",
        "son_harf": baslangic[-1],
        "kelimeler": [baslangic]
    }
    
    await update.callback_query.message.reply_text(
        f"🔗 **KELİME ZİNCİRİ**\n\n"
        f"Başlangıç: {baslangic.upper()}\n"
        f"'{baslangic[-1].upper()}' harfi ile başlayan bir kelime söyle!\n\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def baskent_tahmin_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    ulke = random.choice(list(BASKENTLER.keys()))
    user_games[update.effective_user.id] = {
        "game": "baskent_tahmin",
        "ulke": ulke,
        "baskent": BASKENTLER[ulke]
    }
    
    await update.callback_query.message.reply_text(
        f" **BAŞKENT TAHMİN**\n\n"
        f"Ülke: {ulke}\n\n"
        f"Başkenti neresi?\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def plaka_oyunu_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    sehir = random.choice(list(PLAKALAR.keys()))
    user_games[update.effective_user.id] = {
        "game": "plaka_oyunu",
        "sehir": sehir,
        "plaka": PLAKALAR[sehir]
    }
    
    await update.callback_query.message.reply_text(
        f"🚗 **PLAKA OYUNU**\n\n"
        f"Şehir: {sehir.capitalize()}\n\n"
        f"Plaka kodu nedir?\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def bul_bakalim_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    nesneler = ["telefon", "anahtar", "cüzdan", "saat", "gözlük"]
    gizli = random.choice(nesneler)
    user_games[update.effective_user.id] = {
        "game": "bul_bakalim",
        "nesne": gizli,
        "konum": random.randint(1, 10)
    }
    
    await update.callback_query.message.reply_text(
        f"💡 **BUL BAKALIM**\n\n"
        f"1-10 arasında bir sayı söyle.\n"
        f"Gizli nesneyi bulmaya çalış!\n\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def pi_oyunu_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    pi_digits = "314159265358979323846264338327950288419716939937510"
    user_games[update.effective_user.id] = {
        "game": "pi_oyunu",
        "pi": pi_digits,
        "index": 2
    }
    
    await update.callback_query.message.reply_text(
        f"🔢 **Pİ SAYISI**\n\n"
        f"Pi sayısı: 3.14...\n"
        f"Sıradaki rakamı söyle!\n\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def xo_oyunu_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    board = ["1", "2", "3", "4", "5", "6", "7", "8", "9"]
    user_games[update.effective_user.id] = {
        "game": "xo_oyunu",
        "board": board,
        "sirada": "X"
    }
    
    await goster_tahta(update, context, board)

async def goster_tahta(update: Update, context: ContextTypes.DEFAULT_TYPE, board):
    tahta = (
        f"⭕ **XO OYUNU**\n\n"
        f" {board[0]} | {board[1]} | {board[2]} \n"
        f"-----------\n"
        f" {board[3]} | {board[4]} | {board[5]} \n"
        f"-----------\n"
        f" {board[6]} | {board[7]} | {board[8]} \n\n"
        f"Sıra: {user_games[update.effective_user.id]['sirada']}\n"
        f"Bir numara seç (1-9)"
    )
    await update.callback_query.message.reply_text(tahta, parse_mode='Markdown')

async def sudoku_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    # Basit sudoku
    sudoku = [
        ["5", "3", "_", "_", "7", "_", "_", "_", "_"],
        ["6", "_", "_", "1", "9", "5", "_", "_", "_"],
        ["_", "9", "8", "_", "_", "_", "_", "6", "_"],
        ["8", "_", "_", "_", "6", "_", "_", "_", "3"],
        ["4", "_", "_", "8", "_", "3", "_", "_", "1"],
        ["7", "_", "_", "_", "2", "_", "_", "_", "6"],
        ["_", "6", "_", "_", "_", "_", "2", "8", "_"],
        ["_", "_", "_", "4", "1", "9", "_", "_", "5"],
        ["_", "_", "_", "_", "8", "_", "_", "7", "9"]
    ]
    user_games[update.effective_user.id] = {
        "game": "sudoku",
        "board": sudoku
    }
    
    await update.callback_query.message.reply_text(
        f"🧩 **SUDOKU**\n\n"
        f"Basit bir sudoku başlattım.\n"
        f"Kompleks olduğu için sadece başlangıç yapıyoruz.\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def dogruluk_cesaret_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    secim = random.choice(["doğruluk", "cesaret"])
    if secim == "doğruluk":
        soru = random.choice(DOGRULUK_SORULARI)
    else:
        soru = random.choice(CESARET_SORULARI)
    
    user_games[update.effective_user.id] = {
        "game": "dogruluk_cesaret",
        "tip": secim,
        "soru": soru
    }
    
    await update.callback_query.message.reply_text(
        f"✅ **DOĞRULUK / CESARET**\n\n"
        f"{secim.upper()}!\n\n"
        f"{soru}\n\n"
        f"Yeni soru için /sonraki",
        parse_mode='Markdown'
    )

async def buton_oyunu_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_games[update.effective_user.id] = {
        "game": "buton_oyunu",
        "skor": 0,
        "baslangic": datetime.now()
    }
    
    keyboard = [[InlineKeyboardButton("🔘 TIKLA!", callback_data="buton_tikla")]]
    reply_markup = InlineKeyboardMarkup(keyboard)
    
    await update.callback_query.message.reply_text(
        f" **BUTON OYUNU**\n\n"
        f"10 saniye içinde mümkün olduğunca çok tıkla!\n"
        f"Başlamak için butona tıkla!",
        reply_markup=reply_markup,
        parse_mode='Markdown'
    )

async def duello_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_games[update.effective_user.id] = {
        "game": "duello",
        "can": 3,
        "rakip_can": 3
    }
    
    await update.callback_query.message.reply_text(
        f"⚔️ **DUELLO**\n\n"
        f"Senin canın: ❤️❤️❤️\n"
        f"Rakip canı: ❤️❤️❤️\n\n"
        f"/saldir - Saldır\n"
        f"/defans - Defans yap\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def hafiza_simsek_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    diziler = ["🍎", "🍊", "🍇", "🍓", ""]
    random.shuffle(diziler)
    sirali = diziler[:3]
    
    user_games[update.effective_user.id] = {
        "game": "hafiza_simsek",
        "dizi": sirali
    }
    
    await update.callback_query.message.reply_text(
        f"🧠 **HAFIZA ŞİMŞEK**\n\n"
        f"Dizi: {' '.join(sirali)}\n\n"
        f"5 saniye sonra kaybolacak!\n"
        f"Ezberle!\n\n"
        f"(/hatirla - diziyi söyle)",
        parse_mode='Markdown'
    )

async def casus_kim_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    mekanlar = ["restoran", "uzay gemisi", "hastane", "okul", "plaj"]
    mekan = random.choice(mekanlar)
    
    user_games[update.effective_user.id] = {
        "game": "casus_kim",
        "mekan": mekan,
        "casus": random.choice([True, False])
    }
    
    rol = "CASUS" if user_games[update.effective_user.id]["casus"] else "MASUM"
    
    await update.callback_query.message.reply_text(
        f"🕵️ **CASUS KİM?**\n\n"
        f"Mekan: {mekan}\n"
        f"Senin rolün: {rol}\n\n"
        f"Casusan kim olduğunu bul!\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def sicak_soguk_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    hedef = random.randint(1, 50)
    user_games[update.effective_user.id] = {
        "game": "sicak_soguk",
        "hedef": hedef
    }
    
    await update.callback_query.message.reply_text(
        f"️ **SICAK SOĞUK**\n\n"
        f"1-50 arasında bir sayı tuttum.\n"
        f"Tahmin et, sıcak/soğuk diyeceğim!\n\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def eser_yazar_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    eser = random.choice(list(ESER_YAZAR.keys()))
    user_games[update.effective_user.id] = {
        "game": "eser_yazar",
        "eser": eser,
        "yazar": ESER_YAZAR[eser]
    }
    
    await update.callback_query.message.reply_text(
        f"📖 **ESER - YAZAR**\n\n"
        f"Eser: {eser}\n\n"
        f"Yazarı kim?\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def emoji_bilmece_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    bilmece = random.choice(EMOJI_BILMECELER)
    user_games[update.effective_user.id] = {
        "game": "emoji_bilmece",
        "bilmece": bilmece
    }
    
    await update.callback_query.message.reply_text(
        f"😊 **EMOJİ BİLMECE**\n\n"
        f"{bilmece['emoji']}\n\n"
        f"Bu ne anlama geliyor?\n"
        f"(/stop - durdur)",
        parse_mode='Markdown'
    )

async def dogru_yanlis_basla(update: Update, context: ContextTypes.DEFAULT_TYPE):
    sorular = [
        {"soru": "Dünya düzdür", "dogru": False},
        {"soru": "Su 100 derecede kaynar", "dogru": True},
        {"soru": "Ay bir yıldızdır", "dogru": False},
        {"soru": "İnsanlar 206 kemiğe sahiptir", "dogru": True}
    ]
    soru = random.choice(sorular)
    user_games[update.effective_user.id] = {
        "game": "dogru_yanlis",
        "soru": soru
    }
    
    keyboard = [
        [InlineKeyboardButton("✅ Doğru", callback_data="dogru_yanlis_dogru"),
         InlineKeyboardButton("❌ Yanlış", callback_data="dogru_yanlis_yanlis")]
    ]
    reply_markup = InlineKeyboardMarkup(keyboard)
    
    await update.callback_query.message.reply_text(
        f"✅ **DOĞRU YANLIŞ**\n\n"
        f"{soru['soru']}\n\n"
        f"Doğru mu yanlış mı?",
        reply_markup=reply_markup,
        parse_mode='Markdown'
    )

# Yardımcı fonksiyonlar
async def stop_game(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if user_id in user_games:
        del user_games[user_id]
        await update.message.reply_text(" Oyun durduruldu.\n/menu - Ana menü")
    else:
        await update.message.reply_text("Aktif bir oyununuz yok.")

async def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        " **YARDIM**\n\n"
        "/start - Ana menü\n"
        "/stop - Oyunu durdur\n"
        "/menu - Ana menüye dön\n"
        "/help - Bu yardım mesajı\n\n"
        "Her oyun kendi kuralları ile oynanır.\n"
        "İyi eğlenceler! 🎮"
    )

async def menu_command(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await start(update, context)

def main():
    application = Application.builder().token(TOKEN).build()
    
    # Komut handlerları
    application.add_handler(CommandHandler("start", start))
    application.add_handler(CommandHandler("stop", stop_game))
    application.add_handler(CommandHandler("help", help_command))
    application.add_handler(CommandHandler("menu", menu_command))
    
    # Buton callback
    application.add_handler(CallbackQueryHandler(button_callback))
    
    # Oyun mesaj handlerları
    application.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_game_messages))
    
    print("Bot başlatıldı...")
    application.run_polling(allowed_updates=Update.ALL_TYPES)

async def handle_game_messages(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    
    if user_id not in user_games:
        return
    
    game_type = user_games[user_id]["game"]
    
    if game_type == "kelime_anlatma":
        await kelime_anlatma_tahmin(update, context)
    elif game_type == "bosluk_doldurma":
        await bosluk_doldurma_cevap(update, context)
    elif game_type == "kelime_sarmali":
        await kelime_sarmali_devam(update, context)
    elif game_type == "hizli_matematik":
        await hizli_matematik_cevap(update, context)
    elif game_type == "sayi_oyunu":
        await sayi_oyunu_tahmin(update, context)
    elif game_type == "baskent_tahmin":
        cevap = update.message.text.lower()
        if cevap == user_games[user_id]["baskent"]:
            await update.message.reply_text(f"✅ Doğru! Başkent: {user_games[user_id]['baskent'].capitalize()}")
        else:
            await update.message.reply_text(f"❌ Yanlış! Doğru cevap: {user_games[user_id]['baskent'].capitalize()}")
        del user_games[user_id]
    elif game_type == "plaka_oyunu":
        cevap = update.message.text.strip()
        if cevap == user_games[user_id]["plaka"]:
            await update.message.reply_text(f"✅ Doğru! Plaka: {user_games[user_id]['plaka']}")
        else:
            await update.message.reply_text(f"❌ Yanlış! Doğru cevap: {user_games[user_id]['plaka']}")
        del user_games[user_id]
    elif game_type == "bul_bakalim":
        try:
            tahmin = int(update.message.text)
            if tahmin == user_games[user_id]["konum"]:
                await update.message.reply_text(f"🎉 Buldun! Nesne: {user_games[user_id]['nesne']}")
            else:
                fark = abs(tahmin - user_games[user_id]["konum"])
                if fark <= 2:
                    await update.message.reply_text(" Çok sıcak!")
                elif fark <= 4:
                    await update.message.reply_text("🌡️ Sıcak")
                else:
                    await update.message.reply_text("🥶 Soğuk")
        except:
            await update.message.reply_text("Lütfen 1-10 arası bir sayı gir!")
    elif game_type == "pi_oyunu":
        cevap = update.message.text.strip()
        pi = user_games[user_id]["pi"]
        if user_games[user_id]["index"] < len(pi):
            dogru = pi[user_games[user_id]["index"]]
            if cevap == dogru:
                user_games[user_id]["index"] += 1
                await update.message.reply_text(f"✅ Doğru! Sıradaki: {dogru}")
            else:
                await update.message.reply_text(f"❌ Yanlış! Doğru: {dogru}")
                del user_games[user_id]
    elif game_type == "xo_oyunu":
        try:
            pos = int(update.message.text) - 1
            if 0 <= pos <= 8 and user_games[user_id]["board"][pos] not in ["X", "O"]:
                user_games[user_id]["board"][pos] = user_games[user_id]["sirada"]
                user_games[user_id]["sirada"] = "O" if user_games[user_id]["sirada"] == "X" else "X"
                await goster_tahta(update, context, user_games[user_id]["board"])
            else:
                await update.message.reply_text("Geçersiz hamle! Boş bir kutu seç (1-9)")
        except:
            await update.message.reply_text("1-9 arası bir sayı gir!")
    elif game_type == "dogruluk_cesaret":
        if update.message.text.lower() == "/sonraki":
            await dogruluk_cesaret_basla(update, context)
    elif game_type == "duello":
        if update.message.text.lower() == "/saldir":
            hasar = random.randint(0, 1)
            user_games[user_id]["rakip_can"] -= hasar
            canlar = "❤️" * user_games[user_id]["rakip_can"]
            await update.message.reply_text(f"⚔️ Saldırdın! Hasar: {hasar}\nRakip can: {canlar}")
            if user_games[user_id]["rakip_can"] <= 0:
                await update.message.reply_text("🏆 KAZANDIN!")
                del user_games[user_id]
        elif update.message.text.lower() == "/defans":
            await update.message.reply_text("🛡️ Defans yaptın!")
    elif game_type == "hafiza_simsek":
        if update.message.text.lower() == "/hatirla":
            await update.message.reply_text(f"Dizi: {' '.join(user_games[user_id]['dizi'])}")
            del user_games[user_id]
    elif game_type == "sicak_soguk":
        try:
            tahmin = int(update.message.text)
            hedef = user_games[user_id]["hedef"]
            if tahmin == hedef:
                await update.message.reply_text(f" TEBRİKLER! Sayı: {hedef}")
                del user_games[user_id]
            else:
                fark = abs(tahmin - hedef)
                if fark <= 3:
                    await update.message.reply_text("🔥🔥🔥 ÇOK SICAK!")
                elif fark <= 7:
                    await update.message.reply_text("🔥🔥 Sıcak")
                elif fark <= 15:
                    await update.message.reply_text("🌡️ Ilık")
                else:
                    await update.message.reply_text(" Soğuk")
        except:
            await update.message.reply_text("1-50 arası bir sayı gir!")
    elif game_type == "eser_yazar":
        cevap = update.message.text.lower()
        dogru = user_games[user_id]["yazar"].lower()
        if cevap in dogru or dogru in cevap:
            await update.message.reply_text(f"✅ Doğru! Yazar: {user_games[user_id]['yazar']}")
        else:
            await update.message.reply_text(f"❌ Yanlış! Doğru cevap: {user_games[user_id]['yazar']}")
        del user_games[user_id]
    elif game_type == "emoji_bilmece":
        cevap = update.message.text.lower()
        dogru = user_games[user_id]["bilmece"]["cevap"].lower()
        if cevap in dogru or dogru in cevap:
            await update.message.reply_text(f"✅ Doğru! Cevap: {user_games[user_id]['bilmece']['cevap']}")
        else:
            await update.message.reply_text(f"❌ Yanlış! Doğru cevap: {user_games[user_id]['bilmece']['cevap']}")
        del user_games[user_id]

if __name__ == '__main__':
    main()
