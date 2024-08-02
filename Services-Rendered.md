# Warehousing
* Receive **inventory** from **vendor** -> csv file from vendor (by email?)
* Sort received inventory
* Store sorted inventory

# Fulfilment
* Receive **delivery order** from **vendor**
* Retrive delivery order items from storage
* Load items onto delivery **vans**

# Transportation
* Daily maintenance check on delivery vans
* Last-mile delivery of items to **customers**

# Personnel
## Warehousing
**<u>Inventory Manager</u>:** <br/>
-> Interfaces with **vendors** and receives csv file of _new **inventory**_. <br/>
-> Enters newly received inventory data into _Inventory Database_. <br/>
-> Creates and issues _**storage order**_ to **Store Marshalls** <br/>
-> Interfaces with vendors and receives csv file of _delivery request_. <br/>
-> Interfaces with vendors and raises an objection if _delivery request_ item(s) are not in inventory. <br/>
-> Creates and issues _**retrieval order**_ to **Store Marshalls** <br/>

**<u>Store Marshalls</u>:** <br/>
-> Receives _**storage order**_ from Inventory manager for newly arrived inventory for storage. <br/>
-> Stores newly received inventory on warehouse shelves; specifies shelf ID. <br/>
-> Receives _**retrieval order**_ from Inventory manager for inventory items needed to fulfil customer purchases. <br/>
-> Retrieves inventory from warehouse shelves; specifies items removed from warehouse storage. <br/>