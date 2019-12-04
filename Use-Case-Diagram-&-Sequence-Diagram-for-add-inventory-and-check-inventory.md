Use Case Diagram

![software_arc](https://user-images.githubusercontent.com/57294615/70114719-5ed3cb80-1698-11ea-8c15-07add24d9d49.jpg)

There are 6 use cases in CoffeeMaker which are add recipe, edit recipe, delete recipe, add inventory, check inventory and make coffee. User can manage recipe by adding recipe, editing recipe and deleting editing recipe.Use will also can add and check inventory in the coffee kiosk as well. When the user want to make coffee, the user need to purchase coffee after making coffee.

Sequence Diagram for add inventory

![software_arc_1](https://user-images.githubusercontent.com/57294615/70114801-a4909400-1698-11ea-9b50-457e5be2fa5b.jpg)

Above is the sequence diagram for add inventory use case. When the user want to add inventory, the user has to fill the number of unit of ingredient that want to add such as coffee, milk, sugar and chocolate.After the user finish adding the inventory, the system will print out "inventory successfully added" and return to main page for user to choose another option.

Sequence Diagram for check inventory

![software_arc_2](https://user-images.githubusercontent.com/57294615/70114819-b6723700-1698-11ea-82d9-0d0766a63d5e.jpg)

Above is the sequence diagram for check inventory use case. When the user want to check inventory, the system will retrieve inventory data from inventory class and display number of unit of inventory left in coffee kiosk such as coffee, milk, sugar and chocolate to user.
