# Table View Techniques

## Implementing Table

* Link UITableViewController with the primary UIViewController.
  * Drag table view to view controller circle -- data source
  * Drag table view to view controller circle -- delegate
* Implement the IBOutlet UITableView
* Implement the function to determine the size of the table
```Swift 
func tableView(tableView: UITableView, numberOfRowsInSection section: Int) {
<#code#>}
```
* Implement the function to provide the content for each cell in the table
```Swift 
func tableView(tableView: UITableView, cellForRowAtIndexPath indexPath: NSIndexPath) {
<#code#>}
```
* Define the data collection technique
  * Array, Dictionary