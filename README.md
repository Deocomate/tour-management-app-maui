# Tour Management (.NET MAUI)

A cross-platform desktop app for a travel agency to manage tours, departures, tickets, guides, agencies, customers and staff. Built with .NET MAUI Blazor Hybrid.

## Features

| Screen | What it manages |
|---|---|
| Tours | Tour catalogue |
| Running tours | Tours currently departing |
| Tour tickets | Ticket sales per departure |
| Customers / customer lists | Customer records and passenger lists per tour |
| Tour guides | Guide records and assignments |
| Agencies | Partner sales agencies |
| Staff / Admin | Employee and admin accounts |

Plus a login page and Excel export of lists (ClosedXML).

## Tech stack

- .NET 8, .NET MAUI with Blazor (Razor components in a WebView)
- Microsoft SQL Server via `Microsoft.Data.SqlClient`
- ClosedXML for Excel export

## Running

1. Install Visual Studio 2022 with the **.NET Multi-platform App UI** workload.
2. Create the SQL Server database and set the connection string in the app's configuration.
3. Open `TourManagementMAUI.sln`, pick **Windows Machine** and run.
