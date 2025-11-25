# Metadata Import Guide

Crudapi Admin Web provides a powerful feature for importing metadata, which allows you to define your application's data model in a JSON file and then upload it to the application. This approach can significantly speed up development and ensure consistency across different environments.

## How it Works

The metadata import functionality is handled by the `src/pages/metadata/table/import.vue` component. The process is as follows:

1.  **File Selection:** The user selects a JSON file containing the metadata.
2.  **File Parsing:** The application reads the file and parses it as JSON.
3.  **Data Preview:** The parsed metadata is displayed in a series of tables, allowing the user to review the sequences, tables, and table relations before importing them.
4.  **Submission:** When the user clicks the "Submit" button, the `metadataTableService.import` method is called, which sends the metadata to the backend to be persisted.

## Metadata Structure

The metadata file should be a JSON object with the following properties:

-   `sequences`: An array of sequence objects.
-   `tables`: An array of table objects.
-   `tableRelations`: An array of table relation objects.

### Example

Here is a moderately complex example of a metadata import file that defines a simple order management system with products, customers, and orders.

```json
{
  "sequences": [],
  "tables": [
    {
      "name": "product",
      "caption": "Product",
      "pluralName": "products",
      "tableName": "product",
      "columns": [
        {
          "name": "id",
          "caption": "ID",
          "dataType": "INT",
          "primary": true,
          "autoIncrement": true
        },
        {
          "name": "name",
          "caption": "Name",
          "dataType": "VARCHAR",
          "length": 255
        },
        {
          "name": "price",
          "caption": "Price",
          "dataType": "DECIMAL",
          "precision": 10,
          "scale": 2
        }
      ]
    },
    {
      "name": "customer",
      "caption": "Customer",
      "pluralName": "customers",
      "tableName": "customer",
      "columns": [
        {
          "name": "id",
          "caption": "ID",
          "dataType": "INT",
          "primary": true,
          "autoIncrement": true
        },
        {
          "name": "name",
          "caption": "Name",
          "dataType": "VARCHAR",
          "length": 255
        }
      ]
    },
    {
      "name": "order",
      "caption": "Order",
      "pluralName": "orders",
      "tableName": "order",
      "columns": [
        {
          "name": "id",
          "caption": "ID",
          "dataType": "INT",
          "primary": true,
          "autoIncrement": true
        },
        {
          "name": "customerId",
          "caption": "Customer",
          "dataType": "INT"
        }
      ]
    },
    {
      "name": "order_product",
      "caption": "Order Product",
      "pluralName": "order_products",
      "tableName": "order_product",
      "columns": [
        {
          "name": "orderId",
          "caption": "Order",
          "dataType": "INT"
        },
        {
          "name": "productId",
          "caption": "Product",
          "dataType": "INT"
        }
      ]
    }
  ],
  "tableRelations": [
    {
      "name": "order_customer",
      "caption": "Order to Customer",
      "relationType": "ManyToOne",
      "fromTable": {
        "name": "order"
      },
      "fromColumn": {
        "name": "customerId"
      },
      "toTable": {
        "name": "customer"
      },
      "toColumn": {
        "name": "id"
      }
    },
    {
      "name": "order_product_order",
      "caption": "Order Product to Order",
      "relationType": "ManyToOne",
      "fromTable": {
        "name": "order_product"
      },
      "fromColumn": {
        "name": "orderId"
      },
      "toTable": {
        "name": "order"
      },
      "toColumn": {
        "name": "id"
      }
    },
    {
      "name": "order_product_product",
      "caption": "Order Product to Product",
      "relationType": "ManyToOne",
      "fromTable": {
        "name": "order_product"
      },
      "fromColumn": {
        "name": "productId"
      },
      "toTable": {
        "name": "product"
      },
      "toColumn": {
        "name": "id"
      }
    }
  ]
}
```

### Explanation

This example defines four tables: `product`, `customer`, `order`, and `order_product`.

-   **`product` and `customer`:** These are simple lookup tables with an ID and a name.
-   **`order`:** This table has a many-to-one relationship with the `customer` table, which is defined in the `tableRelations` section.
-   **`order_product`:** This is a join table that creates a many-to-many relationship between the `order` and `product` tables. It has two many-to-one relationships, one with the `order` table and one with the `product` table.

By importing this JSON file, you can quickly create the necessary tables and relationships for a simple order management system without having to manually create them through the UI.
