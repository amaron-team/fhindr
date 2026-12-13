# 1.6.3

- Added a toggle to disable Christmas theme

<br>

- Automatically mute Christmas theme music after playing once
- Updated mute and snow effect buttons with new icons
- Prevent recalculation of SMART scopes for paging requests
- Security updates and small UI tweaks

<br>

- Fixed bug where some additional metadata would be included in Excel export

# 1.6.2

- Small UI improvements
- Fixed bug where SSIN would not be replaced properly when using pseudo v1

# 1.6.1

- Added a render Binary option in the right-click menu
- Added tags in the history modal to indicate what kind of request was executed, if it was not the default
- Make sure table sub requests (like opening a FHIR reference) are also added to debug logging
  
<br>

- Display response headers after POST in a table instead of inside JSON editor
- Updated button text for creating resources
- Security updates
  
<br>

- Fixed issues where expired certificates in truststore could cause incorrect verification errors
- Fixed bug where searching while a modal without dedicated searchbar was opened, would search in the background
- Fixed an issue where Fetch Key ID button no longer worked due to hardened security rules

# 1.6.0

- Added dark mode option
- Added automated async query support for queries like $export. Includes automatic polling and download support
- Added option to include a JSON body with search requests and included indication in history
- Added support for eHealth token exchange
- Added support for eHealth free text field encryption
- Added support for automatic UHMEP transformations
- Added support for eHealth pseudo v2
- Added option to send create requests as PUT or PATCH
- Added certificate keystore import support to make certificate authentication configuration more user-friendly (supports .p12 / .pfx files)
- Added option to reorder repositories manually in the repository list
- Improved advanced debug logging to be more detailed
- Added copy and hide buttons to debug report
- Added ndjson rendering support
- Added a new right-click option to render the narrative
  
<br>

- Autofill the resource type when pasting JSON content in CREATE mode
- Added R4 context to FHIR Path expressions for custom columns
- Separated custom HTTP headers for authentication and FHIR requests
- Updated default columns for Appointment resource
- Updated several modals to prevent loss of unsaved changes when closing the modal
- Updated import feedback to more clearly indicate when nothing could be imported
- Automatically filter sensitive information like secrets and certificates in debug exports
- Restricted auto update behavior to prevent being flagged by antivirus during update
- Security fixes and backend improvements
  
<br>

- Fixed a bug where a / would be added to the POST path where it was not allowed
- Fixed some calculation errors in the JSON viewer when displaying large base64 blobs
- Fixed a bug where the test endpoint could error when the configuration was not saved yet
- Fixed a bug where disconnecting from a repository while in create mode would prevent plain FHIR visualization from working
- Fixed rare caching issue that could cause current session credentials to be lost
- Fixed issue where master password would still be requested after resetting the password
- Resolved an issue where pressing restart to update would update but not restart the application

# 1.5.0

- Added a Master Password to secure configurations and allow logging secrets in the debug report
- Added Fhindr Pro mode that unlocks more advanced features for users with deeper FHIR expertise, Pro mode can be enabled in the settings
- Added Advanced Logging and debug report generation for troubleshooting complex repository interactions
- Added Create Mode, allowing for the creation of new FHIR resources with built-in validation and autocomplete
- Added Custom Column support using FHIRPath or JSONPath expressions, including import/export functionality
- Added a new menu option to Edit Resources, including a resource editor and a built-in live Diff Viewer
- Added new menu option to Delete Resources, including Cascade Option
- Added FHIR Proxy Mode, allowing external tools to use Fhindr as the authentication layer
- Added a new menu option to perform $everything queries
- Added a new menu option to display the current resource and all resolved referenced resources
- Added a new menu option to unpack bundles into separately visualized resources with sorted observations
- Added a new menu option to show Resource History
- Added Breadcrumbs and back buttons for in-table sub-results ($everything, unpack, referenced resources, and history views)
- Added a global settings screen with options for query history limit and From header field
- Added Anthropic AI support and updated default AI models
- Added Markdown and JSON support to the file viewer
- Added attachment URL to the file viewer
- Added a custom search bar to the repository table and the JSON view component
- Added Base URL Alias to prevent UI issues with extremely long repository base URLs
- Added a Test button to the repository configuration screen
- Added support for fragmented reference URN codes in local FHIR bundles
- Added a JWKS Key Selector when multiple certificates are hosted at the same URL
- Added support for custom FHIR Station resource visualization
- Added Identifier Cache for pseudonyms
- Added an option to disable cache for testing authentication flows
- Added Import/Export functionality for favorited queries
- Made user-defined table widths persistent
  
<br>

- Heavily optimized JSON view component to handle extremely large datasets
- Improved search bar (Ctrl+F) focus when opening and closing the search bar
- Updated field selector search to filter keys instead of just highlighting matches
- Updated startup flow to ensure the application window size remains stable during initialization
- Optimized custom modals for better initial content fitting and smoother animations
- Updated excel export feature to use underscores instead of dot-separated headers for better compatibility with external tools
- Updated default paging behavior to use GET requests even when primary queries use POST
- Prefer keeping the same resource selected when paging through multi-resource results
- Added a message when no data is available instead of rendering an empty page
- Double-clicking an interactable cell no longer triggers single-click actions
- Updated auto-update mechanics and UI
- Updated Show JSON option to distinguish between the full search entry and the resource content
- Pressing tab in the resource selector now selects the highlighted field instead of clearing it
- Security updates and various backend performance optimizations
- Small UI sizing tweaks and general improvements
- No longer add trailing slashes to search URLs
  
<br>

- Fixed a bug where search POST requests could fail when using custom ports
- Fixed a bug where authentication windows could hang if a login step encountered an error
- Fixed a bug where multiple = signs could cause parsing errors in the query builder
- Fixed a bug where valueReference and valueUrl fields were unavailable in the field selector
- Fixed a bug where OperationOutcome resources without IDs would fail to open in the detailed JSON view
- Fixed a bug where importing repository configurations would sometimes ignore the selected algorithm
- Fixed a bug where a query from history with no selected resource would not be automatically filled in
- Fixed an issue where the search bar could lose focus while navigating results
- Fixed an issue where multiple HTML fields in a single cell were not correctly recognized
- Fixed a bug where the query history field could trigger an unexpected application refresh
- Prevented table flicker caused by column width calculations during data loading
- Ensured FHIR references in URL fields and JSON view are correctly recognized as clickable links

# 1.4.4

- Removed Christmas Edition

# 1.4.3

- Christmas Edition
  
# 1.4.2

- Make sure a more detailed error message is returned when AI fails to generate a valid response
- Resolved an issue where AI integration could fail to generate a valid response

# 1.4.1

- Cancelling a request during the interactive login will now also close the authentication window
- Prevent a potential crash that could occur while the interactive login window was being closed after successful authentication

# 1.4.0

- Added support for drag and drop FHIR visualization. Take any valid FHIR resource, and Fhindr will visualize it in the same way as if it came from a repository. Referenced resources will be clickable if they are contained within the resource
- Added automatic sorting of Digirelab bundles. When dropping a bundle, the Observations will automatically be sorted in the correct order based on the DiagnosticReport
- Added additional default field selections for DiagnosticReport, Composition, ServiceRequest, Observation, Specimen, OperationOutcome, AuditEvent, extension, DocumentReference, Binary and Provenance
- Significantly improved the Excel export feature, including UI for export progress and improved error detection. Problems will be automatically handled and added to a warnings sheet
- Excel export will now automatically be exported to an encrypted ZIP folder, a password to unlock the Excel file will be provided when exporting
- Added a multipage export option instead of just the current selection. Fhindr will automatically page through all available pages and combine the results 
- Added request timing, all requests will now be timed, and an overview will be shown with detailed timing on every step in the request
- Added a cancel option so requests can be canceled when they hang or take too long to complete
- Added a resource counter to easily see how many resources are in the FHIR bundle
- Renamed the request options to tools to make export tool easier to find
- Increased the number of queries that will be saved to the history from 5 to 15 based on user feedback
- Decreased signed JWT expire time from 2 minutes to 1 minute to be in line with Belgian requirements
- Updated error handling so all errors will now automatically be wrapped in OperationOutcomes, this will allow all errors to be visualized in the table view
- Updated configuration fields to automatically strip leading and trailing spaces
- Updated table headers in Excel export to be dot seperated instead of double underscore
- Changed the main table so all columns have a minimum width, the column will become scrollable when there are a lot of selected fields. This will avoid columns becoming unreadable
- Added a confirmation dialog when deleting favorited queries
- Updated reference detection so Binary references inside uri fields will be recognized as a clickable FHIR reference
- Increased minimum height for the server configuration modal to avoid height changes when switching tabs
- Minor UI improvements and security updates
- Make sure Excel export no longer silently fails when the target file is locked by another process
- Fixed a bug where the main table would not be able to load when separate extensions were included as part of the entry array of a search result
- Fixed a bug where metadata was no longer part of the selectable resources
- Fixed a bug where the field selector could show the wrong fields after disconnecting from a repository while a different resource than the main resource was still selected
- Fixed a bug where the selected algorithm wouldn't be included in the repository export

# 1.3.3

- HTML div elements will now be recognized in the table as an interactable cell and will be rendered when clicked
- Added support for rendering text and HTML attachments
- Added ability to move and resize modals
- Added right-click options to main the content table
- Automatically remove trailing spaces when not using :exact modifier
- Changed color of history query name to differentiate from query resource
- Made sure selected repository automatically scrolls to view when adjusting repository selector size
- Made sure modals auto-scale to content
- Made sure Amaron FHIR Station payload tracing can only be enabled if general tracing is also enabled
- Fixed bug where some extra metadata fields were unintentionally included in Excel export

# 1.3.2

- Added support for several new encryption algorithms when using private key authentication
- Expand repository selector by default to have a better overview of all configured repositories
- Added option to expand and minimize repository selector when querying
- Added option to adjust sidebar width by dragging
- Added option to specify assertion audience when using private key authentication
- Prevent data entry modals from closing when clicking away
- Improved error handling to make sure more error details are included
- Fixed bug where clearing the query history would not update in the UI until the modal was reopened

# 1.3.1

- Improved cell values list UI and added copy value buttons
- Re-enabled auto updates on macOS
- Added informational tooltips to search bar icons
- Include full column path in table header when possible
- Fixed bug where clickable links would not always be highlighted in the cell values list
- Fixed bug where a private key would be requested instead of a secret when using the "client secret as basic auth header" authentication without storing credentials

# 1.3.0

- Completely reworked AI integration settings to allow for custom model configurations and added support for several API formats
- Extended backend token information to ensure compatibility with more FHIR servers
- Added support for Basic authentication
- Added option for OAuth client authentication to include credentials as Basic Auth Header or in the request body
- Added separate option for no authentication
- Added option to send paging requests as GET requests when send as POST is configured
- Added option to parse paging request query into the request body when send as POST is configured
- Added certificate validation and enabled it by default. When available, certificates in the OS truststore will be trusted by default
- Added option to disable certificate validation for requests to the FHIR server
- Added option to disable certificate validation for requests to the authentication server
- Added an indication to error handling if the error was generated while requesting an access token or when actually sending the query to the repository
- Added option to automatically determine and use SMART on FHIR scopes based on the query being sent to the repository
- Added option to select what SMART on FHIR version to use
- Added option to interact with a list of all values contained in a cell for cells that contain multiple values
- Added the ability to add a name and description to favorited queries
- Renamed some authentication methods for clarity
- Fixed bug where paging requests could fail for FHIR servers using a custom port
- Fixed bug where paging queries could fail for some repositories when send as POST was configured
- Fixed bug where duplicate query parameters could be overwritten when sending a request with several parameters with the same key
- Improved some rendering logic to only show relevant fields when configuring a repository
- Tweaked several small UI details
- Backend stability improvements and security fixes

# 1.2.3

- Added a simple query builder to the expanded query modal that allows query parameters to be added as key-value pairs
- Added a notification that there are no fields selected instead of showing an empty table when there are no fields selected
- The field selector will now persist custom column order when switching repository instead of resetting back to the default order
- Removed checkboxes for parents instead of showing them as disabled
- Improved some encoding logic that prevented some url encoded characters from being used in the search query field
- Improved search query alignment and spacing
- Fixed bug where a false boolean would sometimes be displayed as an empty cell in the table view
- Fixed bug where metadata could not be requested when send as POST was enabled
- Fixed bug where cloning a repository connection would clone the credentials but not actually save them
- Resolved an issue where the custom page size setting would add the _count parameter to requests that do not support it

# 1.2.2

- Fixed bug where session credential modal could get stuck when entering credentials
- Use token endpoint as audience when generating client assertions instead of the FHIR repo audience           

# 1.2.1

- Added some tooltip icons with extra information about the advanced options, clicking the icon will also copy an example
- Added the ability to include custom HTTP headers in search requests
- Added private key JWT support for Google repositories
- Added some new menu options for opening the release notes and checking for new versions
- Switching repositories will no longer reset the selected resource and query
- Editing or creating a repository connection will now automatically select the repository instead of resetting the selection
- To prevent conflicts with editing, session credentials will now be requested upon initiating the first search request, instead of when selecting the repository
- Fixed bug where search bar could appear as a white box instead of correctly rendering
- Fixed bug where requesting the next page while sending the query as a POST request would not work for some repositories
- Fixed bug where the authentication code flow window could get stuck right before completing the authentication

# 1.2.0

- Added authorization code flow support
- Added option to search on the entire page by pressing ctrl+f
- Added option to open base64 encoded images and pdf files by clicking the data field in the table
- Right-clicking a repository name now gives the option to edit, clone or delete the repo
- Added option to expand the query window by clicking the expand icon
- Added option to see recent query history and resend requests with one click
- Added option to save queries, so they can be resent with one click
- Added clone option to repository configuration
- Added import option when configuring a new repository
- Added export repository configuration options
- Added configurable default search query field
- Added default page size option
- Added FHIR Station tracing options
- Added option to send FHIR queries as POST instead of GET
- Added option to configure custom JWT token extensions
- Added pseudonymization for patient identifiers
- Fixed bug where changing a field in the field selector while not on the main resource tab would automatically switch the selected tab to default
- Fixed bug where a "failed to load public key" error would be thrown during private key JWT authentication when no JWKS url was configured

# 1.1.2

- Fixed bug where previous button wasn't working properly for servers that use the prev keyword instead of previous
- Optimized some modal scaling when using high OS scaling
- Prevent application from trying to update on macOS if application is not trusted
- Fixed bug where hovering over table header could cause columns to be hidden

# 1.1.1

- Fixed scaling issues when OS scaling was not set to 100%
- Made sure selectable resources become scrollable instead of stacking when there are too many to display on screen at once
- Fixed bug where no resource would be selected if the user clicked away before confirming selection

# 1.1.0

- Added Include, revinclude & everything query support
- Added option to only store credentials for the current session instead of persisting after restart
- Added option to export selected fields of a query result to excel
- Added additional headers in backend calls to prevent caching issues
- Optimized JSON viewer for large datasets
- Fixed bug where saved credentials could only be changed, not removed
- Fixed bug where next page would still be clickable even if there was no next page available
- Switched separator from | to , for combined array results
- Improved small UI details
- Added support for resource parameter (required for some FHIR repositories)

# 1.0.2

- Updated color scheme + AI models

# 1.0.1

- Fixed small bug where lastupdated sort would not be filled in automatically before using AI generator

# 1.0.0 

***Initial release version***


# 0.0.1 - 0.0.X

***Internal development versions***
