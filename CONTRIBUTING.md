# Contributing

Thank you for contributing to CrudApp. Keep changes focused and preserve the existing Windows Forms and Microsoft Access architecture.

## Development Setup

1. Install Visual Studio 2022 with **.NET desktop development**.
2. Install the 64-bit Microsoft Access Database Engine.
3. Open `CrudApp.sln`.
4. Restore NuGet packages and build for `x64`.
5. Run the application to exercise the complete CRUD workflow.

## Before Submitting

- Rebuild the solution in both Debug and Release configurations.
- Exercise Create, Read, Search, Update, and Delete.
- Test with a clean copy of `cruddb.accdb`.
- Ensure no database passwords or personal data are committed.
- Do not commit Visual Studio output directories or generated `.accdb` lock files.
- Keep UI changes consistent with the existing WinForms controls and validation behavior.
- Add or update documentation when behavior, requirements, or database fields change.

## Database Changes

Microsoft Access database changes require extra care:

- Document any table or field changes in `README.md`.
- Include an updated `CrudApp/cruddb.accdb`.
- Preserve compatibility with the existing connection string.
- Confirm create, read, update, and delete paths after the schema change.

## Pull Requests

Include in the pull request:

- A concise summary of the change
- The issue or motivation, if applicable
- Database or configuration changes
- Manual test steps and observed results
- Screenshots for visible UI changes
