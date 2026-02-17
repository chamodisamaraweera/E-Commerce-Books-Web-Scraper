# E-Commerce-Books-Web-Scraper

In this robot, I learnt how to scrape listings for e-commerce sites, in this case, an online bookstore. The objective of this project is to calculate the inventory value of all stock on hand. The bot opened each page, scraped the quantity of stock on hand and price for each SKU, multiplied the two and summed them all together, and save the scraped data into an Excel sheet and sorts the results by inventory value.

### Skills Gained:

- Used Table Extraction and Get Text activities to capture structured data such as titles, prices, and categories from HTML pages.
- Implemented While and For Each loops to iterate through product listings and handle pagination.
- Applied string functions (Split, Replace, Trim) to clean and normalize scraped text values.
- Converted scraped strings to numeric data types (integers and decimals) for calculations.
- Calculated per-SKU inventory value and total stock value using expressions in the workflow.
- Dynamically added columns to DataTables and populated rows using object arrays before export.
- Used Append Range, Write Range, and Write Cell to save and update scraped data in Excel.
- Sorted Excel ranges by inventory value and wrote data to different sheets for clearer reporting.
- Used debugging tools like Step Into and test workflows to validate scraping logic and Excel output.
