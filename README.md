# The_Empire_Shop_bot

Telegram shop bot written in 2021. It sells TIE fighters (TIE-fighter, TIE-defender, TIE-interceptor) with pickup points on Star Wars planets.

## Features

- Product catalog with descriptions, prices and photos (`images/`).
- Shopping basket: add, remove, clear.
- Choice of a delivery point (Tatooine, Coruscant, Lothal).
- Order confirmation and order status tracking (paid, delivered, taken).
- Payment through the QIWI API (`plata.py`).
- Orders and baskets stored in SQLite (`db.db`).

## Tech stack

Python, pyTelegramBotAPI (`telebot`), SQLite, `requests`.

## Getting started

```
pip install pyTelegramBotAPI requests
python main.py
```

The bot token is set in `main.py` and the QIWI credentials in `plata.py`. Replace them with your own values before running.

## Structure

```
main.py      bot handlers and menus
shop_bd.py   SQLite access (users, orders, basket)
plata.py     payment
images/      product pictures
```
