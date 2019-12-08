Welcome to the CoffeeMaker-2019 wiki! Please retrieve the required architectural documentations for this CoffeeMaker application. Submit your design documents here.
***


Use Case Diagram of Coffee Maker

![use case diagram coffee maker](https://user-images.githubusercontent.com/48169885/69932619-be9a6d00-1506-11ea-87f8-63ea7ba223fa.JPG)

There are 6 use cases in CoffeeMaker. The first one is
manage recipe. User can manage recipe by adding recipe, deleting recipe and also editing recipe. The other use cases will be add inventory, check inventory, view recipe list, make coffee and purchase coffee. Make coffee use case has included purchase coffee use case. Therefore, the user must purchase coffee after he/she makes coffee.

***

Design Class Diagram

![design class diagram](https://user-images.githubusercontent.com/48169885/69936344-7bde9200-1512-11ea-80d1-1e8eda337613.png)

Figure above shows the design class diagram of Coffee Maker. There are 4 main classes in Coffee Maker which are Recipe, CoffeeMaker, RecipeBook and Inventory. The Main class is act as the controller class in this case. The arrow between each classes indicate the dependency relationship between them. For example, CoffeeMaker class is dependent on Inventory class because Coffeemaker can access Inventory to perform operation. 

***
Communication Diagram / Collaboration Diagram for ******Add Inventory****** Use Case

![commonicationdiagram(add inventory)](https://user-images.githubusercontent.com/48169885/70386821-839dab00-19d8-11ea-948e-9afde0ac61d4.jpg)

Figure above is the collaboration diagram of Add Inventory use case. 
* 4 is the return message from Main to user when inventory is added successfully.