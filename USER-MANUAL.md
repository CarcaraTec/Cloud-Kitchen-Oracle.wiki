##  Project Overview
Cloud Kitchen is a restaurant management application designed to streamline daily operations and enhance the efficiency of gastronomic establishments. This manual aims to guide users through the main features of the application, facilitating seamless navigation and effective utilization.
<br><br>

## Acessing the Application
To access Cloud Kitchen, follow the steps below:

- Open a web browser in your computer
- Enter the public server's IP address in the address bar http://168.138.135.134:5173/dash
- Press "Enter" to access the application's home page
<br> 

## Key Features
### Daily Dashboard View

By opening the application link or clicking on the "Dashboard" item in the sidebar, you can view daily information such as reservations, team that worked on the day and best-selling products

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/567d51a0-1d82-4d2f-b7e7-1db61718b7b2" alt="HomeDash" width="900"/>

Using the calendar located in the upper right corner, you can choose a day to view:
- <b><i>In the first section:</i></b> A graph with the number of reservations made during the hours of the chosen day;
- <b><i>In the second section:</i></b> A graph with the number of reservations during the days of the week referring to the chosen day;
- <b><i>In the third section:</i></b> A table of employees who worked that day and their respective functions;
- <b><i>In the fourth section:</i></b> The best-selling products of the chosen day
<br>

### General Panels

By clicking on the "Painel" item in the sidebar, you can visualize specific information in dedicated panels, including stock, orders, suppliers, and dish performance

<i><b>ESTOQUE</b></i>

In the "Estoque" tab you can view:
* A table of the ingredients that are stored in your stock, the category and quantity of each one
* Through the text box above the table you can search for a specific input you want to find

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/0ad1e380-bb3d-4ba8-b0b5-111734d61cde" alt="PainelEstoque" width="900"/>
<br><br><br>

<i><b>NOTAS</b></i>

In the "Notas" tab you can view:
* Four cards that represent information about the services that are respectively:
  - Total revenue
  - Total services 
  - Average length of stay in the restaurant 
  - Average billing of orders

* A table with the service commands containing:
  - Quantity of items
  - Note price
  - Opening and closing times of the command
  - Employee who provided the service

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/85b60d23-7f01-40b0-992a-ffabfe1aa97c" alt="PainelComandas" width="900"/>
<br><br><br>

<i><b>FORNECEDOR</b></i>

In the "Fornecedor" tab you can view:

* A table with registered suppliers, containing:
  - Name and category
  - Location and delivery time
  - CNPJ and telephone

* Through the text box above the table you can search for a specific supplier you want to find

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/b9a16623-8b30-4f64-89c4-af2c6593ffcd" alt="PainelFornecedor" width="900"/>
<br><br><br>

<i><b>PRATOS</b></i>

In the "Pratos" tab you can view:

* Six graphs containing, respectively, data from:
  - Best-selling main dishes
  - Best-selling desserts
  - Best-selling drinks
  - Least-selling main dishes
  - Less sold desserts
  - Least sold drinks

* These graphs quantify the performance of dishes, desserts and drinks throughout the period that records are stored.

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/16643e9a-25d3-4ff9-9615-391500e626f7" alt="PainelPratos" width="900"/>
<br><br><br>

### Personnel Management

By clicking on the "Gestão" item in the sidebar, you can track service distribution, average staff ratings, and manage team details
* View graphs depicting service distribution and average ratings.
* Consult the staff table, click on an employee for additional details

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/0483a00d-3037-487b-bef8-3e00ab70c7af" alt="GestaoPessoal" width="900"/>

On this screen you can choose a range of days from the calendar above to view:
- <i><b>On the first card:</b></i> A pie chart showing the employees who worked in that period of time and the percentage of services provided by each one
- <i><b>On the second card:</b></i> A bar chart showing the employees who worked in that period of time and the average evaluation scores each received
- And below a table containing all your employees where you can view their role and their day off
<br>

If you click on the name of one of your employees in the table, you can go to that employee's specific page, where it shows:
- How many services he performed out of the total number of services
- What is your average rating
- Reviews received

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/8ff5dc47-a0c3-465a-978d-bb5b84a17a76" alt="GestaoFuncionario" width="900"/>
<br><br><br>

### Operations Panel

By clicking on the "Operações" item in the sidebar, you can record: 
- Purchases
- Stock entries and exits 
- And set alerts for low stock or near expiry
<br>

<i><b>REGISTRAR COMPRA</b></i>

In the "Registrar Compra" tab you can:
* Insert a purchase order for a product, determining the value, the supplier and also have the possibility of adding more items in the same purchase order

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/7c040a7d-a753-440e-b658-4fb80a394de5" alt="OperacoesCompra" width="800"/>
<br><br><br>

<i><b>ENTRADA ESTOQUE</b></i>

In the "Entrada estoque" tab you can:
* Register the entry of an ingredient into your stock, informing the weight, quantity, expiration date and which purchase order that product came from

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/d83c81b6-109b-4eee-b1bd-3c7ee55959a3" alt="OperacoesEntrada" width="800"/>
<br><br><br>

<i><b>SAÍDA ESTOQUE</b></i>

In the "Saída estoque" tab you can:
* Record the departure of an ingredient from your stock, informing how much came out, for what reason and in the preparation of which dish it was used

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/c0e494cd-847e-4698-a750-e1ea876cda21" alt="OperacoesSaida" width="800"/>
<br><br><br>

<i><b>ALERTA</b></i>

In the "Alerta" tab you can:
* Configure a custom name for your alert, choose the trigger condition:
  - Low stock or
  - Expiration date
* The reference parameter used:
  - If it is for low stock, the parameter will be the quantity in % of your stock limit for that product to be notified
  - If it is expiry date, how many days before the product reaches its expiry date do you want to be notified

* And the email to send the alert

<img src="https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/assets/89170220/804322ca-aaea-427c-9748-7074090e74aa" alt="OperacoesAlerta" width="800"/>
<br><br><br>

[Return to top](https://github.com/CarcaraTec/Cloud-Kitchen-Oracle/wiki/USER-MANUAL/_edit#project-overview)

