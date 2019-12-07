![state](https://user-images.githubusercontent.com/57699904/70371403-81bae580-190d-11ea-8457-6deba24dc321.PNG)

#### The above diagram is state machine diagram for inventory class. At the initial state, all inventory is assigned to a quantity of 15, which puts them in fill state. Whenever one of the inventory becomes 0, it becomes a half-empty state. It will enter the empty state when all inventory becomes 0.  The below code is used to execute calculation to check the ingredient.

`public synchronized boolean useIngredients(Recipe r) {
        if (this.enoughIngredients(r)) {
            coffee += r.getAmtCoffee();
            milk -= r.getAmtMilk();
            sugar -= r.getAmtSugar();
            chocolate -= r.getAmtChocolate();
            return true;
        } else {
            return false;
        }
    }`

#### I suggest putting status for every ingredient to check the status of the ingredient rather than executing calculation to check whether it is still available or not.