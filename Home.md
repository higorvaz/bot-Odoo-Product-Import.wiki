Welcome to the bot-Odoo-Product-Import wiki!

In this project we can quickly add products to an Odoo latest version with image, quantity, price, cost, category, reference, EAN and weight informations.

Screencast
https://www.youtube.com/watch?v=7eI1tEW_WaE

#Requirements Firefox
1. Install Selenium IDE Firefox Addon
2. Install the Addon extensions (datadriven.js, generate-random.js, goto_sel_ide.js and user-extensions.js)
![Selenium IDE extensions](https://raw.githubusercontent.com/higorvaz/bot-Odoo-Product-Import/master/artfacts/Selenium-extensions.png)
3. Prepare a simple select of the products and generate a html table, for this I used HeidiSQL where the bot will find the products informations
4. Edit robo.plusti#L26 and inform the quantity of the products to loop through
5. Edit robo.plusti#L36 and inform the link with the database name
6. Edit robo.plusti#L62 and inform Odoo email/username
7. Edit robo.plusti#L67 and inform Odoo password

#Requirements Odoo
1. Install the Inventory App
2. Install the Point of Sale app
3. Create or import product categories with a simple CSV file (On Inventory and POS apps).
4. The Odoo must have been set to English default language, as the commands look for some terms to work


PAY ATTENTION : This bot is intended to use in a clean and fresh Odoo install, it is NOT securely to use in a production database!

#RUNNING
Just open the Selenium IDE and open the file: robo.plusti and click on play button.

It is possible to adjust some commands in order to work properly according your Apps installed.
Just open an Issue and we will help you run link the screencast above.


QUESTIONS MAYBE ANSWERED BY THE ISSUES PAGE.
Thanks and peace from Brazil