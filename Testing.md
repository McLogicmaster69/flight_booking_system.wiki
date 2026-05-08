# Automated Tests:
## Merging

In order to merge onto main, all automated tests must pass. The commands that must pass are:

```
./gradlew test
./gradlew ktlintCheck
```

The Kotlin lint check is to ensure that all code is formatted to an acceptable standard. The normal test is to check that the program compiles and passes some basic tests.

## Tests

The automated tests in `./gradlew test` include:

* Database tests
* Base data class tests
* Route tests

# Manual Tests:

Manual tests were conducted as a method to test the functionality of all of the route functions. This decison was made as the route functions typically require user input gathered through the use of a UI or require data from hidden inputs from the webpage.

Through our UX pilot testing and HCI evaluation, we tested many of the route functions.
- These include:
  - handleLoadPage()
  - handleBookLoad()
  - handleHelpLoad()
  - handleSearchResults()
  - handleGetResult()
  - handleLogInLoad()
  - handleLogInPost()
  - handleLogOut()
  - handleVerifyLoad()
  - handleVerifyPost()
  - handleSendVerification()
  - handleStaffLoginLoad()
  - handleStaffLoginPost()
  - handleStaffDashboardLoad()
  - handleGetAssignment()
  - handleSettingsLoad()
  - handleAdminLoad()
  - handleCheckoutPost()
  - handlePaymentPost()
  - handleCreatePaymentIntent()
  - handleConfirmBooking()
  - handlePaymentSuccessLoad()
  - handleManageLoad()
  - handleBookingSearch()
  - handleRefundBooking()
  - handleManageFlightsLoad()
  - handleEditFlightLoad()
  - handleFlightDetailsLoad()
  - handleCreateFlightPost()
  - handleUpdateFlightPost()
  - handleDeleteFlightPost()

You can refer to the metrics in [HCI Evaluation.pdf](https://github.com/user-attachments/files/27520887/2850.HCI.Evaluation.pdf), or the server logs in 
[P1.txt](https://github.com/user-attachments/files/27520888/P1.txt) and
[P2.txt](https://github.com/user-attachments/files/27520889/P2.txt)

- The route functions that were not tested during UX pilot testing and HCI evaluation are:
  - handleManageRoutesLoad()
  - handleEditRouteLoad()
  - handleCreateRoutePost()
  - handleUpdateRoutePost()
  - handleDeleteRoutePost()
  - handleManagePlanesLoad()
  - handleEditPlaneLoad()
  - handleCreatePlanePost()
  - handleUpdatePlanePost()
  - handleDeletePlanePost()
  - handleManagePlaneDataLoad()
  - handleEditPlaneModelLoad()
  - handleEditManufacturerLoad()
  - handleCreatePlaneModelPost()
  - handleUpdatePlaneModelPost()
  - handleDeletePlaneModelPost()
  - handleCreateManufacturerPost()
  - handleUpdateManufacturerPost()
  - handleDeleteManufacturerPost()

However, all of these functions follow the same idea, format, and logic as the following set of functions, which were formally tested in the UX pilot testing:
- handleManageFlightsLoad()
- handleEditFlightLoad()
- handleFlightDetailsLoad()
- handleCreateFlightPost()
- handleUpdateFlightPost()
- handleDeleteFlightPost()

It is also important to note that these functions all serve the same purpose; allow an admin user to view, edit, and delete entries from specific tables in the database (ie, manageFlights.kt handles FlightData and manageStaff handles StaffData, etc)

Moreover, we tested them seperately anyway to ensure that they function correctly and that they do not delete entries that are in use.

[HCI Evaluation.pdf](https://github.com/user-attachments/files/27520887/2850.HCI.Evaluation.pdf)
[P1.txt](https://github.com/user-attachments/files/27520888/P1.txt)
[P2.txt](https://github.com/user-attachments/files/27520889/P2.txt)
