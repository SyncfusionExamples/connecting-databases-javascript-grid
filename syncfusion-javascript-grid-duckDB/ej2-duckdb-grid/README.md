# DuckDB with Syncfusion JavaScript Grid

A sample showing how to use DuckDB-Wasm with the Syncfusion JavaScript Data Grid. DuckDB runs in the browser, so the sample does not require a database server.

## What the sample does

- Loads retail sales data from `retail_sales.parquet` into DuckDB.
- Uses SQL queries to perform paging, sorting, filtering, and searching.
- Supports adding, editing, and deleting records during the browser session.

Changes are stored in the browser's DuckDB database and are not saved to the Parquet file. Refreshing the page restores the original sample data.

## Run locally

The sample uses plain JavaScript with CDN references and does not require npm installation or a build tool.

1. Open the project folder in Visual Studio Code.
2. Right-click `index.html` and select **Open with Live Server**.
3. The application opens in the browser and displays the Syncfusion JavaScript Data Grid.

> The application requires a local HTTP server. Opening `index.html` directly using the `file://` protocol is not supported. An internet connection is required to load the CDN resources.

## How it works

`index.html` loads the Syncfusion EJ2 Grid and starts `index.js`. The `index.js` file handles paging, sorting, filtering, searching, and CRUD operations through the functions defined in `duckdb.js`.

The `duckdb.js` file initializes DuckDB-Wasm, loads the Parquet dataset, and executes SQL queries to retrieve and modify records.