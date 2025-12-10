📘 Exchange Order Book

A simple yet powerful Order Book implementation inspired by real-world trading exchanges.
This project demonstrates how buy/sell orders are stored, matched, and processed in a typical exchange system.

It includes:
- Order creation
- Order matching
- Price sorting
- Trade execution logic
- Partial order fills
Perfect for learning how exchanges like Binance, Coinbase, NSE, etc. manage orders internally.

🧪 How It Works

A user places a BUY or SELL order
Orders are stored in the order book
The matching engine checks if:
    -highest BUY price ≥ lowest SELL price
  -If yes → a trade is executed

Order book updates automatically
