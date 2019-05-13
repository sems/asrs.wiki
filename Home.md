Welcome to the asrs wiki!

# Sample code for testing

This is will be placed in the `main.java:main` if not described otherwise. 

## Orders from the database

```java
// Init dataserver
DataServer dataServer = new DataServer();

// getOrders will return an Arraylist<> of order(s)
ArrayList<Order> orders = dataServer.getOrders();
```

## Filling Storage with orders

```java
// Init dataserver and storage
DataServer dataServer = new DataServer();
Storage storage = new Storage();

// getOrders & getStorageItems will return an Arraylist<>
ArrayList<Order> orders = dataServer.getOrders();
ArrayList<StorageItem> items = dataServer.getStorageItems();

// Fill storage
for (StorageItem si: items) {
    storage.addItemToStorage(si);
}
```

## Set order to picked

If the picking of a order item has been completed call the following. In this example we will get the first order with the first product
```java
// Shorter
orders.get(1).getOrderItems().get(0).setPickingCompleted();

// Longer but better to read
Order o1 = orders.get(0);
OrderItem oi1 = o1.getOrderItems().get(0);
oi1.setPickingCompleted();
``` 

## Testing the sorting (nearest neighbour) algorithm

```java
/**
 * The main.java.
 */
public class Main {
    /**
     * The entry point of application.
     *
     * @param args the input arguments
     */
    public static void main(String[] args) {
        // Init dataserver and TSP
        DataServer dataServer = new DataServer();
        TSP tsp = new TSP();
        ArrayList<StorageItem> items = dataServer.getStorageItems();
        
        // Making list of all storage items by removing some.
        java.util.List<StorageItem> needToRemove = new ArrayList<>();
        for (int i = 0; i < 30; i++) {
            needToRemove.add(getRandomElement(items));
        }
        items.removeAll(needToRemove);
        
        // Shuffle the items for beter visualization.
        Collections.shuffle(items);
        System.out.println(items);

        // Calculate fasted route.
        ArrayList<StorageItem> sorted = tsp.calculateRoute(items);
        System.out.println(sorted);
    }

    // Important for getting a randon StorageItem for deletion
    private static StorageItem getRandomElement(ArrayList<StorageItem> list){
        Random rand = new Random();
        return list.get(rand.nextInt(list.size()));
    }
}

```

## Generate PDF from specific order.

```java
        // Init dataserver
        DataServer dataServer = new DataServer();

        // getOrders will return an Arraylist<> of order(s)
        Order order = dataServer.getOrder(113);

        pdf pdf = new pdf(order);
        try {
            pdf.generate();
        } catch (FileNotFoundException | DocumentException e) {
            e.printStackTrace();
        }
```