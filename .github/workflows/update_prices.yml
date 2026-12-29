import json
from datetime import datetime
import yfinance as yf

# Inserisci qui i ticker come su Directa (senza .MI)
TICKERS = ["SWDA", "EIMI", "AGGH", "VWCE", "XEON"]

def fetch_borsa_italiana_prices():
    prices = {}
    for ticker in TICKERS:
        yf_symbol = f"{ticker}.MI"
        try:
            data = yf.Ticker(yf_symbol)
            hist = data.history(period="5d")
            if not hist.empty:
                last_price = float(hist["Close"].iloc[-1])
                prices[ticker] = round(last_price, 4)
                print(f"OK: {ticker} ({yf_symbol}) = {prices[ticker]} €")
            else:
                print(f"ATTENZIONE: nessun dato per {yf_symbol}")
        except Exception as e:
            print(f"ERRORE su {yf_symbol}: {e}")

    output = {
        "updated_at": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
        "market": "Borsa Italiana (.MI / Directa ETFplus)",
        "prices": prices
    }

    with open("prices.json", "w", encoding="utf-8") as f:
        json.dump(output, f, indent=2, ensure_ascii=False)

if __name__ == "__main__":
    fetch_borsa_italiana_prices()
