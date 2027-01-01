# CrudApp

CrudApp is a Windows desktop customer-record application built with C# and Windows Forms. It demonstrates create, read, update, and delete operations against a Microsoft Access database.

<p align="center">
  <img src="CrudApp/Resources/CRUD.jpg" alt="CrudApp application artwork" width="720">
</p>

## Features

- Create a customer with name, date of birth, licensed status, and contact number
- Read customer records into a list view
- Search for a customer by ID
- Update an existing customer record
- Delete a customer record
- Validate required form fields and database operations
- Use a bundled Microsoft Access database

## Technology

| Area | Technology |
| --- | --- |
| Language | C# |
| UI framework | Windows Forms |
| Runtime | .NET 8 (`net8.0-windows8.0`) |
| Database | Microsoft Access (`.accdb`) |
| Database provider | `System.Data.OleDb` |
| Development environment | Visual Studio 2022 |

## Requirements

- Windows 10 or later
- .NET 8 Desktop Runtime for x64
- Visual Studio 2022 with the **.NET desktop development** workload
- Microsoft Access Database Engine 2016 or a compatible 64-bit ACE OLE DB provider
- The Microsoft 64-bit `Microsoft.ACE.OLEDB.12.0` provider

The project targets `x64`, so install and use the 64-bit database provider and 64-bit .NET runtime. Using 32-bit provider or Visual Studio components with this build configuration can cause provider-loading errors.

## Getting Started

### Run with Visual Studio

1. Clone the repository.
2. Open `CrudApp.sln` in Visual Studio 2022.
3. Confirm the solution platform is `x64`.
4. Restore dependencies.
5. Press **F5** or select **Start**.

The application copies `CrudApp/cruddb.accdb` to the build output directory and opens it from the resource-based connection string:

```text
Provider=Microsoft.ACE.OLEDB.12.0;
Data Source=cruddb.accdb;
Persist Security Info=False;
```

### Build from the command line

From the repository root:

```powershell
dotnet restore .\CrudApp.sln
dotnet build .\CrudApp.sln --configuration Release
```

To run the application:

```powershell
dotnet run --project .\CrudApp\CrudApp.csproj
```

The release executable is written below `CrudApp\bin\x64\Release\net8.0-windows8.0\`.

## Using the Application

The main window contains four tabs:

- **Create** - Enter a customer name and contact number, choose a date of birth and licensed status, then select **Create**.
- **Read** - Select **Read** to load all records into the customer list.
- **Update** - Enter a customer ID and select **Search**. Edit the returned values and select **Update**.
- **Delete** - Enter a customer ID and select **Search**. Review the record, then select **Delete**.

Name and contact number are required for create and update operations. Existing IDs are used to locate records for update and delete operations.

## Database

The database file is `CrudApp/cruddb.accdb`. It is not recreated automatically when the source file is changed. Before releasing or distributing the application, include a valid copy of the database and ensure the destination account has write permission.

The application expects a table named `Details` with these fields:

| Field | Access type | Purpose |
| --- | --- | --- |
| `ID` | AutoNumber | Primary record identifier |
| `CustomerName` | Text | Customer name |
| `DOB` | Date/Time | Customer date of birth |
| `Licensed` | Yes/No | Licensed status |
| `ContactNumber` | Text | Contact number |

`ID` is read-only in the UI and is assigned by Microsoft Access. Create operations insert a new row; update and delete operations identify the row with `ID`.

## Project Structure

```text
CrudApp/
├── CrudApp.sln
└── CrudApp/
    ├── CrudApp.csproj          # .NET project configuration and dependencies
    ├── Program.cs              # Application entry point
    ├── FormCRUD.cs             # WinForms event handling and validation
    ├── FormCRUD.Designer.cs    # Designer-generated controls and layout
    ├── Database.cs             # Microsoft Access data operations
    ├── Customer.cs             # Customer data model
    ├── cruddb.accdb            # Bundled Microsoft Access database
    ├── App.config              # Application configuration
    ├── Properties/
    │   ├── Resources.resx      # Database connection string and resources
    │   └── Settings.settings   # Visual Studio settings
    └── Resources/              # Application images
```

## Architecture

The application follows a small, direct WinForms architecture:

```text
CRUDForm
   ├── validates and collects form input
   ├── creates a Customer model
   └── calls Database
          └── executes parameterized OleDb SQL
                    └── cruddb.accdb
```

`Database.cs` owns connection creation and CRUD SQL. `Customer.cs` represents the in-memory record passed between the form and database layer.

## Troubleshooting

### `Microsoft.ACE.OLEDB.12.0` provider is not registered

- Confirm the 64-bit Microsoft Access Database Engine is installed.
- Confirm the project and executable target `x64`.
- Restart Visual Studio after installing the provider.

### `cruddb.accdb` is missing or read-only

- Confirm `cruddb.accdb` is inside `CrudApp`.
- Confirm **Copy to Output Directory** is set to **PreserveNewest** in `CrudApp.csproj`.
- Run the application from a writable location.
- Check that another process does not have exclusive access to the database file.

### Database connection or write failures

- Confirm the database table is named `Details`.
- Confirm `ID`, `CustomerName`, `DOB`, `Licensed`, and `ContactNumber` are present.
- Confirm the running application has permission to write to `cruddb.accdb` and its containing folder.
- In Visual Studio, rebuild the solution after changing the database file so copied output is refreshed.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and contribution guidelines.

## License

No license is currently specified for this repository. Add a license file before publishing the project if others should be permitted to use or distribute the code.
