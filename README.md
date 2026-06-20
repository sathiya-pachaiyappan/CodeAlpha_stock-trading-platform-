# CodeAlpha_stock-trading-platform-
import java.util.*;
import java.io.*;

public class StockTradingPlatform {

    // ── Stock ──────────────────────────────────────────────
    static class Stock {
        String symbol, name;
        double price;

        Stock(String symbol, String name, double price) {
            this.symbol = symbol;
            this.name   = name;
            this.price  = price;
        }

        void fluctuate() {
            // Random price movement ±5 %
            double change = (Math.random() * 10 - 5) / 100;
            price = Math.max(1, price * (1 + change));
        }
@Override public String toString() {
            return String.format("%-6s %-20s $%.2f", symbol, name, price);
        }
    }

    // ── Transaction ────────────────────────────────────────
    static class Transaction {
        String type, symbol;
        int    quantity;
        double price;

        Transaction(String type, String symbol, int quantity, double price) {
            this.type     = type;
            this.symbol   = symbol;
            this.quantity = quantity;
            this.price    = price;
        }

        @Override public String toString() {
            return String.format("%-4s %-6s %4d shares @ $%.2f", type, symbol, quantity, price);
}
    }

    // ── User ───────────────────────────────────────────────
    static class User {
        String username;
        double balance;
        Map<String, Integer>     portfolio    = new HashMap<>();
        List<Transaction>        transactions = new ArrayList<>();

        User(String username, double balance) {
            this.username = username;
            this.balance  = balance;
        }

        void buy(Stock stock, int qty) {
            double cost = stock.price * qty;
            if (cost > balance) { System.out.println("Insufficient funds!"); return; }
            balance -= cost;
portfolio.merge(stock.symbol, qty, Integer::sum);
            transactions.add(new Transaction("BUY", stock.symbol, qty, stock.price));
            System.out.printf("Bought %d shares of %s at $%.2f. Balance: $%.2f%n",
                              qty, stock.symbol, stock.price, balance);
        }

        void sell(Stock stock, int qty) {
            int owned = portfolio.getOrDefault(stock.symbol, 0);
            if (owned < qty) { System.out.println("Not enough shares to sell!"); return; }
            balance += stock.price * qty;
            portfolio.put(stock.symbol, owned - qty);
            if (portfolio.get(stock.symbol) == 0) portfolio.remove(stock.symbol);
            transactions.add(new Transaction("SELL", stock.symbol, qty, stock.price));
            System.out.printf("Sold %d shares of %s at $%.2f. Balance: $%.2f%n",
                              qty, stock.symbol, stock.price, balance);
        }
void showPortfolio(Map<String, Stock> market) {
            System.out.println("\n--- Portfolio: " + username + " ---");
            System.out.printf("Cash Balance : $%.2f%n", balance);
            if (portfolio.isEmpty()) { System.out.println("No stocks held."); return; }
            double totalValue = balance;
            System.out.printf("%-6s %8s %10s %12s%n", "Symbol", "Shares", "Price", "Value");
            System.out.println("--------------------------------------------");
            for (Map.Entry<String, Integer> e : portfolio.entrySet()) {
                Stock s = market.get(e.getKey());
                double val = s.price * e.getValue();
                totalValue += val;
                System.out.printf("%-6s %8d %10.2f %12.2f%n",
                                  e.getKey(), e.getValue(), s.price, val);
            }
            System.out.println("--------------------------------------------");
System.out.printf("Total Portfolio Value: $%.2f%n", totalValue);
        }

        void showHistory() {
            System.out.println("\n--- Transaction History ---");
            if (transactions.isEmpty()) { System.out.println("No transactions yet."); return; }
            for (Transaction t : transactions) System.out.println(t);
        }
    }

    // ── Main ───────────────────────────────────────────────
    static Map<String, Stock> market  = new LinkedHashMap<>();
    static Scanner            scanner = new Scanner(System.in);
    static User               user;

    public static void main(String[] args) {
        initMarket();
System.out.println("============================================");
        System.out.println("         STOCK TRADING PLATFORM             ");
        System.out.println("============================================");
        System.out.print("Enter your username: ");
        String uname = scanner.nextLine().trim();
        user = new User(uname.isEmpty() ? "Trader" : uname, 10000.00);
        System.out.printf("Welcome, %s! Starting balance: $10,000.00%n", user.username);

        boolean running = true;
        while (running) {
            System.out.println("\n--- MENU ---");
            System.out.println("1. View Market");
            System.out.println("2. Buy Stock");
            System.out.println("3. Sell Stock");
            System.out.println("4. View Portfolio");
            System.out.println("5. Transaction History");
            System.out.println("6. Refresh Prices");
            System.out.println("7. Exit");
            System.out.print("Choose option: ");
switch (getInt()) {
                case 1: showMarket();          break;
                case 2: buyStock();            break;
                case 3: sellStock();           break;
                case 4: user.showPortfolio(market); break;
                case 5: user.showHistory();    break;
                case 6: refreshPrices();       break;
                case 7: running = false; System.out.println("Goodbye!"); break;
                default: System.out.println("Invalid option.");
            }
        }
    }

    static void initMarket() {
        market.put("AAPL", new Stock("AAPL", "Apple Inc.",        178.50));
        market.put("GOOGL",new Stock("GOOGL","Alphabet Inc.",     141.20));
        market.put("MSFT", new Stock("MSFT", "Microsoft Corp.",   415.30));
        market.put("AMZN", new Stock("AMZN", "Amazon.com Inc.",   186.70));
        market.put("TSLA", new Stock("TSLA", "Tesla 
Inc.",        245.80));
        market.put("NVDA", new Stock("NVDA", "NVIDIA Corp.",      875.40));
        market.put("META", new Stock("META", "Meta Platforms",    520.10));
        market.put("NFLX", new Stock("NFLX", "Netflix Inc.",      628.90));
    }

    static void showMarket() {
        System.out.println("\n--- LIVE MARKET DATA ---");
        System.out.printf("%-6s %-20s %10s%n", "Symbol", "Company", "Price");
        System.out.println("------------------------------------");
        for (Stock s : market.values()) System.out.println(s);
    }

    static void buyStock() {
        showMarket();
        System.out.print("Enter stock symbol: ");
        String sym = scanner.nextLine().trim().toUpperCase();
        Stock s = market.get(sym);
if (s == null) { System.out.println("Stock not found."); return; }
        System.out.print("Enter quantity: ");
        int qty = getInt();
        if (qty <= 0) { System.out.println("Invalid quantity."); return; }
        user.buy(s, qty);
    }

    static void sellStock() {
        if (user.portfolio.isEmpty()) { System.out.println("You have no stocks to sell."); return; }
        user.showPortfolio(market);
        System.out.print("Enter stock symbol to sell: ");
        String sym = scanner.nextLine().trim().toUpperCase();
        Stock s = market.get(sym);
        if (s == null) { System.out.println("Stock not found."); return; }
        System.out.print("Enter quantity: ");
        int qty = getInt();
        if (qty <= 0) { System.out.println("Invalid quantity."); return; }
user.sell(s, qty);
    }

    static void refreshPrices() {
        for (Stock s : market.values()) s.fluctuate();
        System.out.println("Prices refreshed!");
        showMarket();
    }

    static int getInt() {
        try { return Integer.parseInt(scanner.nextLine().trim()); }
        catch (NumberFormatException e) { return -1; }
    }
}