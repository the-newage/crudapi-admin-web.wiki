# Business Data Management

Crudapi Admin Web provides a powerful and dynamic interface for managing your business data. The application's core philosophy is to drive the UI from metadata, resulting in a flexible and adaptable system. This approach is heavily reliant on the `CTableListRead.vue` component, which is the cornerstone of the business data management module.

## CRUD Operations

The application supports the full range of CRUD (Create, Read, Update, Delete) operations in a highly dynamic and reusable manner.

### Implementation

The `src/pages/business/table` directory contains thin wrapper components (`new.vue`, `list.vue`, `edit.vue`) that primarily serve to host the `CTableListRead.vue` component. This reusable component is responsible for the heavy lifting. It fetches table metadata via `metadataTableService.getByName`, which provides the information needed to dynamically construct the UI. The component's methods, such as `onNewClickAction`, `onEditClickAction`, and `onDeleteClickAction`, handle user interactions by calling the corresponding methods in the `tableService`. This centralized approach ensures a consistent user experience and simplifies maintenance.

## Data Import/Export

Crudapi Admin Web allows you to easily import and export data in various formats.

### Implementation

The `onImportClickAction` method in `CTableListRead.vue` navigates to the `import.vue` page, which handles the data import process. For exporting, the `onExportClickAction` and `onExportXmlClickAction` methods leverage the `tableService.export` and `tableService.exportXml` methods to generate and download data files in either Excel or XML format. This functionality is also driven by the metadata, ensuring that the exported data accurately reflects the current schema.

## Dynamic Forms

The application's forms are dynamically generated based on your database schema. This means that when you add or remove a field from your database, the UI will automatically update to reflect the change without requiring any code modifications.

### Implementation

The `loadMeta` method in `CTableListRead.vue` is the heart of the dynamic form generation. It fetches the table's metadata, which includes column definitions, data types, and other properties. This information is then used to dynamically generate the columns of the data table and the fields of the search form. The `queryColumns` data property is a prime example of this, as it is used to generate the search form's input fields with the appropriate type (e.g., text input, toggle switch) based on the data type of each column.
