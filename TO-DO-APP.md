# To Do App

## Implementing Table

* Link UITableViewController with the primary UIViewController.
  * Drag table view to view controller circle -- data source
  * Drag table view to view controller circle -- delegate
* In storyboard view/ select table/ right view [select Table View Cell]/ Enter the identifier ex. "Cell"
* Implement the IBOutlet UITableView
* Implement the function to determine the size of the table
```Swift 
func tableView(tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
<#code#>
return Int}
```
* Implement the function to provide the content for each cell in the table
```Swift 
func tableView(tableView: UITableView, cellForRowAtIndexPath indexPath: NSIndexPath) -> UITableViewCell{
<#code#>
return cell}
```
* Define the data collection technique
  * Array, Dictionary

## KeyBoard Functions

* Ability to close keyboard when user press outside of input field

* Ability to close keyboard after user hits return
