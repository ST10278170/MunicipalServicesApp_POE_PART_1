**YouTube Link -** https://youtu.be/X3o9FoHCbx8?si=lTDdAb_KP9wgTbK4


# MunicipalServicesApp_POE_PART_1
Windows Forms Municipal Issue Reporting System

Overview
The Municipal Services Reporting System is a desktop application designed to help community members report municipal issues such as:

Water leaks
Electrical faults
Road damage
Sanitation problems
General utilities issues

Municipal staff can view, filter, search, edit, delete, and export these issues using a clean, user‑friendly interface.

Features

Issue Reporting
Capture location, category, description, and optional media path
Automatic timestamping
Validation for required fields

Issue Management

View all issues in a DataGridView
Sort by any column
Search by location or description
Filter by category
Reset filters
View detailed issue information
Edit existing issues
Delete issues

Data Export
Export issues to CSV
Export issues to PDF (iTextSharp)

User Interface
Unified theme across all forms
Professional layout
Splash screen
Clean navigation between forms


Architecture

Core Components
Issue.cs – Represents a single municipal issue
IssueRepository.cs – In‑memory storage using List<Issue>
ReportIssuesForm.cs – Capture new issues
ViewIssuesForm.cs – Manage and export issues
EditIssueForm.cs – Modify existing issues
MainForm.cs – Application menu
SplashScreenForm.cs – Startup screen

Design Approach
Modular Windows Forms architecture
Repository pattern for issue storage
Consistent UI theming method applied across all forms
Separation of logic and UI components


Exporting
CSV Export
Issues are exported using standard file writing operations.

PDF Export
Uses iTextSharp to generate professional PDF reports including:
Title
Timestamp
Issue details
Separator lines

Testing Checklist
Add issue
Edit issue
Delete issue
Search issues
Filter issues
Reset filters
Export CSV
Export PDF
Navigate between forms
Validate required fields
