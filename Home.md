# Quick overview

![image](https://user-images.githubusercontent.com/32239261/162627371-2522e5e1-3df8-4c6c-9a65-48ef333a0257.png)

**Holy Spreadsheet** is a Windows desktop WPF application that helps you to format your text data that you can copy from CSV, XLSX or anywhere you need. The app is based on **custom MVVM** framework based on **Unity Container** as DI container.

The main idea of app is to provide an one-click possibility to transform spreadsheet content into set of rows that you can use in your SQL query. Another example of use is transforming text copied from SQL selection result into CSV table where each cell is wrapped, for example, into double quotes. Or you just can reformat your CSV content.

There always two steps you do using this app:
1. Split source text into separate cells and rows specifying delimiter.
2. Specify output delimiter, cell wrapping symbols, row wrapping symbols and generate new text content using selected options.

# Get app
Go to [latest release](https://github.com/ValeryDeviatkin/HolySpreadsheet/releases/latest). Download **HolySpreadsheetSetup.exe** from the Assets and run it _(note that app is not signed for the moment, so you will see the warning)_. Install **.NET 5** on your machine to run the app. App uses [Squirrel + GitHub](https://github.com/Squirrel/Squirrel.Windows/blob/develop/docs/using/github.md) method to maintain deploy, distribution and updates, so you will get a new version of the app automatically if it was installed on your machine.

# How it works

### 1. Main screen
This is the main and the only screen of the app.
> ![image](https://user-images.githubusercontent.com/32239261/162621021-5f3d02ef-eddc-44ff-ae5a-97b06736b0d6.png)

### 2. Copy from clipboard
Click in the text area of the **Input** region to fill it with content from the clipboard.
> ![image](https://user-images.githubusercontent.com/32239261/162625672-e5355987-76bd-43ab-a103-97f9fcb24961.png)

### 3. Specify delimiter
Specify **Delimiter** in the **Grid** region and click **Process** to split text from the **Input** region into table.
> ![image](https://user-images.githubusercontent.com/32239261/162625764-7322fa33-b498-4d8a-aa17-ac638c960116.png)

### 4. Indicate empty cells
Red cells indicate if there are empty cells in table.
> ![image](https://user-images.githubusercontent.com/32239261/162625869-5207b465-0f17-4000-b6f0-204360c49524.png)

### 5. Reorder columns
Drag table column headers to reorder them.
> ![image](https://user-images.githubusercontent.com/32239261/162625947-edb4c85c-a3f5-4f24-b6b1-dcb53057d3ad.png)

### 6. Deactivate column
Right click column header and then chose **Deactivate** option from context menu to exclude column from the result. Deactivated columns have grey background.
> ![image](https://user-images.githubusercontent.com/32239261/162626045-947611b5-ed1c-4a11-b4a8-e394b24f1348.png)

### 7. Disable cell wrapping
Chose **Disable cell wrapping** option from context menu to disable cell formatting for selected column (it disables **Cell wrapper** option from the **Output** region). Columns with deactivated formatting have orange background.
> ![image](https://user-images.githubusercontent.com/32239261/162626339-04c96f6d-b4be-43ab-8bc8-37f735b9908c.png)

### 8. Set output options and process
Specify **Output** options and click **Process**. **Row wrapper** is what from the left and right from each row. **Cell wrapper** is what from the left and right from each cell.
> ![image](https://user-images.githubusercontent.com/32239261/162626462-7c495c1d-e9f4-4620-ab37-c5e81c40de7d.png)

### 9. See result
As result we can see following text. As we can see first column was wrapped with quotes, and second wasn't because we have deactivated wrapping for this column. Also one column is not in the result, because it was deactivated.
> ![image](https://user-images.githubusercontent.com/32239261/162626599-ecc139e0-ee35-454e-ae19-2ea2e550a01a.png)

### 10. Remove duplicates
Right click in the result text area to see context menu. Chose **Remove duplicates** to get rid of duplicates.
> ![image](https://user-images.githubusercontent.com/32239261/162627264-12ed5b30-988c-4d88-847f-ed285a4a9024.png)

### 11. Copy to clipboard
Click in the result text area to copy text to clipboard. Then use it in your Insert SQL statement.
> ![image](https://user-images.githubusercontent.com/32239261/162626732-24134f01-031b-4ab1-acaf-e7fb437a4fc6.png)

### 12. Quick actions
You can use quick formatting presets from context menu in the **Output** region. They fire **Process** with predefined **Delimiter**, **Row wrapper**, **Cell wrapper** options, so you haven't to set the manually to apply most used configurations.
> ![image](https://user-images.githubusercontent.com/32239261/162626934-5b045204-e133-4ba9-9524-c2e8f506b866.png)

### 13. Extra quick actions
You can do the same with **Quick** buttons on the left side of app window. All these button will **COPY TEXT FROM CLIPBOARD** first. Then they will perform both **Grid** and **Output** processing. Note that all the actions will use selected **Delimiter** option to split input text. And **Quick** **Process** button will also use all the **Output** settings.
> ![image](https://user-images.githubusercontent.com/32239261/162627030-80cf3a7f-1b48-4987-be88-4f6849b41b28.png)
