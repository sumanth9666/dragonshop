# 🐉 DragonShop — Voice-Driven ACP-Inspired Shopping Assistant (Day 9)

**DragonShop** is a voice-interactive shopping assistant inspired by the **Agentic Commerce Protocol (ACP)**.  
It allows users to browse products, filter items, and place orders using natural conversation.  
The assistant communicates with backend Python functions that simulate a merchant’s catalog and ordering system.

This project focuses on:
- Voice-first commerce  
- Structured catalog lookups  
- Order creation  
- JSON-based persistence  
- ACP-inspired separation of “conversation” and “commerce logic”

---

## 🎯 Core Features

### 🛍️ 1. Voice + Text Shopping Interaction  
DragonShop supports both:
- 🎤 Voice input (speech-to-text)  
- ⌨️ Typed input  

Users can:
- Explore products  
- Filter by price, category, or attributes  
- Select items  
- Place orders  
- Ask for recent purchases  

All through natural language.

---

### 📦 2. ACP-Inspired Merchant Layer (Python Functions)

DragonShop never performs catalog logic internally.  
Instead, it calls backend functions such as:

```python
list_products(filters)
create_order(line_items)
get_last_order()
