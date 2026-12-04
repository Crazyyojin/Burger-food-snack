# Burger-food-snack

Eugene's Burgers Food Snacks Ordering System

This is a food snacks and drink ordering program I made in C for school. You pick what you want to eat, choose a size, pay (or choose cash on delivery), and the program prints a receipt and saves it to a file.

What it can do

- Order food, then add drinks if you want
- Choose sizes for some items, like Medium, Large, or Family for pizza and fries
- Pay with Cash on Delivery, GCash, or PayMaya
- For GCash and PayMaya, enter your mobile number and an OTP (you get 3 tries)
- See a receipt with the date, your orders, the total, and the payment status
- Check your past orders anytime from the main menu

Files

- `Eugenegwapo.c` - the main program and the menu
- `Eugeneorder.h` - the menu, taking orders, and the input helpers
- `Eugenepayment.h` - everything about payment and the OTP
- `Eugenereceipt.h` - printing the receipt, saving it, and viewing order history

## How to run it

Put all 4 files in the same folder, then compile `Eugenegwapo.c`:

```bash
gcc Eugenegwapo.c -o order
./order
```

If you're on Windows, run `order.exe` instead.

 How to use it

1. Type `1` to start a new order.
2. Pick an item, choose a size if it has one, then type how many you want. Type `0` when you're done.
3. The program asks if you want to add drinks. Type `yes` or `no`.
4. Choose how you want to pay. For GCash or PayMaya, type an 11-digit number that starts with `09`, then type the OTP shown on the screen.
5. Your receipt shows up and gets saved in `Receipts.txt`.
6. To see your old orders, type `2` in the main menu.

Good to know

- The GCash and PayMaya payments are only a simulation, so no real money is used. The OTP is shown on the screen instead of being sent to a phone.
