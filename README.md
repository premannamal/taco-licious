# Taco-licious - Taco Ordering Application

TACO-licious POS application replaces manual paper tickets with a fast, accurate, and guided ordering experience for both staff and customers.

• Full Customization: Lets customers easily build tacos exactly how they want them and add sides or drinks to the same order.

• Transparent Pricing: Shows real-time price updates as ingredients are added or removed.

• Order Tracking: Provides status updates (e.g., Received, Preparing, Ready for Pickup) when ordering online or waiting at the counter.


## Description of the Project

What this project is?

The TACO-licious POS System is an easy-to-use digital cash register and ordering app built for TACO-licious, a growing custom taco shop. It replaces the shop's old pen-and-paper ordering process with a fast, reliable computer system.

Why we are building it?

Right now, staff write down every custom taco order by hand. Because the shop is getting busier, writing orders on paper slows down the line, makes it easy to miscalculate prices for extra toppings, and sometimes leads to mistakes in the kitchen when handwriting is hard to read. It also means customers can only order in person.

What the app will do?

• Make Customizing Easy: Guides cashiers step-by-step as customers pick their taco shell, meat, salsa, and extras.

• Handle the Math Automatically: Instantly adds up the total cost—including extra charges for items like guacamole—and calculates tax so there are no pricing mistakes.

• Speed Up Checkout: Lets staff quickly take cash or card payments and print or display a clean, easy-to-read receipt.

• Keep the Kitchen Organized: Sends clear, digital order tickets straight to the kitchen staff so every taco is made right the first time.

• Get Ready for Online Ordering: Built in a clean, organized way (using Object-Oriented Design) so that later on, the shop can easily connect this exact same

## Hierarchy

![tacalicious-drawio.png](../../Downloads/tacalicious-drawio.png)

## Features


1. Ordering & Customization

• Step-by-Step Taco Builder: Walks staff through picking a taco shell, protein, toppings, and sauces so nothing gets forgotten.

• Custom Modifications: Easily add extra portions, or put sauces on the side.

• Combos, Sides & Drinks: Add chips, salsa, churros, or beverages to the same order alongside custom tacos.

2. Automatic Pricing & Checkout

• Instant Price Calculation: Automatically updates the total as ingredients are added, including upcharges for premium extras like guacamole or double meat.

• Digital & Printed Receipts: Generates a clear, itemized receipt showing every taco and its chosen toppings.

3. Kitchen & Order Management

• Clear Kitchen Tickets: Sends neat, easy-to-read digital orders directly to the kitchen screen or printer—eliminating messy handwriting mistakes.

• Order Status Tracking: Tracks every order from Placed → Preparing → Ready for Pickup.

• Easy Order Cancels: Lets staff quickly cancel an item before the order is sent to the kitchen.

4. Built for Future Growth

• Online Ordering Ready: Because the app separates the "ordering brain" from the register screen, TACO-licious can later plug in a website or mobile app without rebuilding the system from scratch.

• Daily Sales Summary: Tracks total orders and revenue at the end of the day so the owner knows what sold best.

## User Stories

• As a cashier, I want to build a custom taco step-by-step (shell, protein, toppings, extras), so that I don’t miss any required customer choices.

• As a cashier, I want the system to automatically calculate base prices, extra topping fees, so that I don't make manual math mistakes during rush hours.

• As a cashier, I want to add items or remove toppings or cancel from an active order before checkout, so that I can easily handle last-minute customer changes.

• As a cashier, I want to generate a clear, itemized receipt after payment, so that customers have proof of purchase and can verify their custom toppings.

• As a line cook, I want to receive clear, standardized digital order tickets instead of handwritten notes, so that I don't make mistakes from hard-to-read handwriting.

• As a customer, I want to customize every ingredient on my taco and add sides or drinks, so that I get my meal made exactly the way I like it.

• As a customer, I want to see how much extra toppings cost as I build my order, so that there are no surprises at checkout.

• As a shop owner, I want to easily add new toppings, shells, or menu items without rewriting the whole system, so that I can update the menu as the business grows.

## Setup

### Prerequisites

- Java 27 (Amazon Corretto), the version used in class.
- IntelliJ IDEA Community Edition: <https://www.jetbrains.com/idea/download/>

### Running the application

1. In IntelliJ: File > Open, pick the project folder, press Open.
2. Wait for IntelliJ to finish indexing (progress bar at the bottom).
3. Open `src/main/java/com/pluralsight/tacalocious/Main.java`.
4. Right-click inside the file and choose Run 'Main.main()'.

### Data and configuration

- The receipts are spooled to receipts folder next to src folder. The program writes it at the end after
  submission of order. The files pattern yyyymmdd-hh24miss.txt 

## Technologies Used

- Java 27
- IntelliJ IDEA

## Demo
<b>Main Menu

![Screenshot](./Screenshot_1.png)

<b>Order signature Tacos</b>
![Screenshot](./Screenshot_2.png)

## A piece of code I am proud of

I'm proud of implementing the Signature Tacos bonus feature using inheritance. By having StreetTacos and 
SuperBurrito extend Taco, their constructors pre-load all the default ingredients, while still letting 
customers add extra toppings just like a custom taco.


## Future Work 

• Online Ordering Ready: Because the app separates the "ordering brain" from the register screen, Taco-licious can later plug in a website or mobile app without rebuilding the system from scratch.
• Daily Sales Summary: Can be made to track total orders and revenue at the end of the day so the owner knows what sold best.

## Resources

-Week 6: Inheritance, Week 7: Advanced OOP

## Author

- **Prem Annamalai**

## Thanks

- Thank you to Mr. Matt C for providing valuable feedback.
