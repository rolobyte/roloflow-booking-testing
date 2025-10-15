# RoloFlow Booking Plugin - Manager Testing Guide

**Version:** 1.0.2 Beta  
**Role:** Manager (roloflow_manager)  
**Access Level:** Manage bookings, services, employees, schedules, and view reports

---

## Table of Contents
1. [Manager Role Overview](#manager-role-overview)
2. [Initial Login](#initial-login)
3. [Dashboard Access](#dashboard-access)
4. [Bookings Management](#bookings-management)
5. [Services Management](#services-management)
6. [Employee Management](#employee-management)
7. [Schedule Management](#schedule-management)
8. [Holidays Management](#holidays-management)
9. [Add-ons Management](#add-ons-management)
10. [Packages Management](#packages-management)
11. [Reports Access](#reports-access)
12. [Frontend Booking Form Testing](#frontend-booking-form-testing)
13. [Manager Limitations](#manager-limitations)

---

## Manager Role Overview

### Manager Capabilities
As a Manager, you have the following permissions:
- ✅ View and manage all bookings
- ✅ Create, edit, and delete services
- ✅ Manage employee assignments
- ✅ Set employee schedules and availability
- ✅ Approve/reject time-off requests
- ✅ Manage holidays
- ✅ Manage add-ons and packages
- ✅ View reports and analytics
- ✅ Create manual bookings for customers

### Manager Restrictions
- ❌ Cannot access plugin settings (payment gateways, email configuration)
- ❌ Cannot manage custom fields
- ❌ Cannot edit email templates
- ❌ Cannot create/delete employee user accounts (can only assign services)

---

## Initial Login

### Test: Manager Login
1. Log in to WordPress with manager credentials
2. Navigate to **RoloFlow** in the left sidebar
3. **Expected Result:** Menu displays with available options:
   - Dashboard
   - Bookings
   - Services
   - Employees
   - Schedule
   - Holidays
   - Add-ons
   - Packages
   - Reports

4. **Expected Result:** These menu items should NOT be visible:
   - Custom Fields (Admin only)
   - Email Templates (Admin only)
   - Settings (Admin only)

### Test: Verify Manager Permissions
1. Try to access settings page directly via URL:
   ```
   /wp-admin/admin.php?page=roloflow-settings
   ```
2. **Expected Result:** Access denied or redirected to dashboard

---

## Dashboard Access

### Test: View Dashboard
1. Navigate to **RoloFlow → Dashboard**
2. **Expected Result:** Dashboard displays:
   - **Today's Appointments** - List of bookings for today
   - **This Week's Statistics:**
     - Total bookings
     - Total revenue
     - Pending bookings count
   - **Recent Bookings** - Last 10 bookings
   - **Quick Actions:**
     - Create New Booking button
     - View All Bookings button
   - **Employee Status** - Which employees are working today

### Test: Quick Create Booking
1. Click **Create New Booking** button on dashboard
2. **Expected Result:** Booking creation modal opens
3. Complete booking form (see Bookings Management section)

---

## Bookings Management

### Test: View All Bookings
1. Navigate to **RoloFlow → Bookings**
2. **Expected Result:** Table displays all bookings with columns:
   - Booking Number
   - Customer Name
   - Service/Package
   - Employee
   - Date & Time
   - Status (color-coded badge)
   - Payment Status (color-coded badge)
   - Actions (View, Cancel)

### Test: Filter Bookings by Status
1. Use status filter dropdown
2. Select **Confirmed**
3. **Expected Result:** Only confirmed bookings display
4. Test other filters:
   - Pending
   - Cancelled
   - Completed
   - No Show
5. Select **All Statuses** to reset filter

### Test: Filter Bookings by Date Range
1. Click on **Start Date** field
2. Select a start date (e.g., first day of current month)
3. Click on **End Date** field
4. Select an end date (e.g., last day of current month)
5. Click **Apply Filter**
6. **Expected Result:** Only bookings within date range display

### Test: Search Bookings
1. Use search box to search by:
   - Customer name (e.g., "Jane")
   - Booking number (e.g., "BK-2025-001")
   - Customer email
2. **Expected Result:** Matching bookings display

### Test: View Booking Details
1. Click **View** button on any booking
2. **Expected Result:** Modal displays complete booking information:
   - **Customer Information:**
     - Name
     - Email
     - Phone
     - Address
   - **Booking Details:**
     - Booking number
     - Service or package name
     - Employee assigned
     - Appointment date
     - Appointment time
     - Duration
   - **Add-ons:** (if any selected)
   - **Pricing:**
     - Service/package price
     - Add-ons price
     - Total price
   - **Payment Information:**
     - Payment status
     - Payment method
     - Payment ID (if paid online)
   - **Status:** Current booking status
   - **Notes:** Customer notes or special requests
   - **Custom Fields:** (if any filled)

### Test: Cancel Booking
1. Click **Cancel** button on a confirmed booking
2. **Expected Result:** Confirmation dialog appears
3. Enter cancellation reason: "Customer requested cancellation"
4. Click **Confirm Cancellation**
5. **Expected Result:**
   - Booking status changes to "Cancelled"
   - Payment status updates if applicable
   - Cancellation email sent to customer
   - Time slot becomes available again
   - Success message displays

### Test: Reschedule Booking
1. Click **Edit** button on a booking
2. Change the appointment date to a different available date
3. Select a new time slot
4. Click **Update Booking**
5. **Expected Result:**
   - Booking updated with new date/time
   - Rescheduling email sent to customer
   - Old time slot freed up
   - New time slot marked as booked

### Test: Create Manual Booking
1. Click **Add New Booking** button
2. **Step 1 - Select Service/Package:**
   - Choose between Services or Packages tab
   - Select a service (e.g., "Haircut")
   - Click **Next**
3. **Step 2 - Select Employee:**
   - Verify only employees assigned to selected service display
   - Select an employee
   - Click **Next**
4. **Step 3 - Select Add-ons:**
   - Select any add-ons (optional)
   - Verify total price updates
   - Click **Next**
5. **Step 4 - Select Date & Time:**
   - Select an available date from calendar
   - Select an available time slot
   - Click **Next**
6. **Step 5 - Customer Details:**
   - Enter customer information:
     - Name: "John Customer"
     - Email: "john@example.com"
     - Phone: "555-9876"
     - Address: "456 Oak Ave"
   - Add notes if needed
   - Click **Next**
7. **Step 6 - Confirmation:**
   - Review all details
   - Select payment method: "Pay on Location"
   - Click **Create Booking**
8. **Expected Result:**
   - Booking created successfully
   - Booking number generated
   - Confirmation email sent to customer
   - Booking appears in bookings list

### Test: Mark Booking as Completed
1. Find a booking with past date and "Confirmed" status
2. Click **Mark as Completed**
3. **Expected Result:**
   - Status changes to "Completed"
   - Booking moved to completed bookings

### Test: Mark Booking as No Show
1. Find a booking with past date
2. Click **Mark as No Show**
3. Confirm action
4. **Expected Result:**
   - Status changes to "No Show"
   - Appropriate record kept for reporting

---

## Services Management

### Test: View All Services
1. Navigate to **RoloFlow → Services**
2. **Expected Result:** Table displays all services with:
   - Service name
   - Description
   - Duration (minutes)
   - Price
   - Buffer time
   - Status (Active/Inactive)
   - Actions (Edit, Delete)

### Test: Create New Service
1. Click **Add New Service** button
2. Fill in service details:
   - **Name:** "Hair Styling"
   - **Description:** "Professional hair styling service"
   - **Duration:** 45 (minutes)
   - **Price:** 40.00
   - **Buffer Time:** 15 (minutes)
   - **Status:** Active (checked)
3. Click **Save Service**
4. **Expected Result:**
   - Service created successfully
   - Service appears in services list
   - Service available for booking

### Test: Edit Service
1. Click **Edit** button on a service
2. Modify service details:
   - Change price from 40.00 to 45.00
   - Update description
3. Click **Update Service**
4. **Expected Result:**
   - Service updated successfully
   - New price reflected in booking form
   - Existing bookings retain original price

### Test: Deactivate Service
1. Click **Deactivate** button on a service
2. Confirm action
3. **Expected Result:**
   - Service marked as inactive
   - Service no longer appears in booking form
   - Existing bookings with this service remain unchanged

### Test: Delete Service
1. Click **Delete** button on an inactive service (not assigned to any employees)
2. Confirm deletion
3. **Expected Result:**
   - Service deleted from system
   - Cannot delete if service has bookings or employee assignments

### Test: Service Validation
1. Try to create a service without a name
2. **Expected Result:** Error message "Service name is required"
3. Try to create a service with duration = 0
4. **Expected Result:** Error message "Duration must be greater than 0"
5. Try to create a service with negative price
6. **Expected Result:** Error message "Price cannot be negative"

---

## Employee Management

### Test: View All Employees
1. Navigate to **RoloFlow → Employees**
2. **Expected Result:** Table displays all employees with:
   - Employee name
   - Email
   - Assigned services
   - Status (Active/Inactive)
   - Actions (Assign Services, View Schedule)

**Note:** As a Manager, you cannot create new employee user accounts. This must be done by an Administrator.

### Test: Assign Services to Employee
1. Click **Assign Services** button for an employee
2. **Expected Result:** Modal opens with checklist of all services
3. Select services:
   - ☑ Haircut
   - ☑ Hair Styling
   - ☑ Hair Coloring
4. Click **Save Assignments**
5. **Expected Result:**
   - Services assigned to employee
   - Employee now available for these services in booking form
   - Assigned services displayed in employee row

### Test: Remove Service from Employee
1. Click **Assign Services** for an employee
2. Uncheck a previously assigned service
3. Click **Save Assignments**
4. **Expected Result:**
   - Service removed from employee
   - Employee no longer available for that service in booking form
   - Warning if employee has future bookings for that service

### Test: View Employee Schedule
1. Click **View Schedule** button for an employee
2. **Expected Result:** Modal displays:
   - Weekly availability schedule
   - Upcoming bookings
   - Approved time-off dates
   - Total hours per week

### Test: View Employee Bookings
1. Click **View Bookings** button for an employee
2. **Expected Result:** Filtered view showing only that employee's bookings
3. Verify you can see:
   - Past bookings
   - Current bookings
   - Future bookings

---

## Schedule Management

### Test: View Schedule Page
1. Navigate to **RoloFlow → Schedule**
2. **Expected Result:** Page displays:
   - Employee selector dropdown
   - Availability table (when employee selected)
   - Time-off requests section
   - Add Availability button

### Test: Set Employee Availability
1. Select an employee from dropdown
2. Click **Add Availability** button
3. Configure schedule:
   - **Day:** Monday
   - **Start Time:** 09:00 AM
   - **End Time:** 05:00 PM
   - **Active:** Yes (checked)
4. Click **Save Availability**
5. **Expected Result:**
   - Availability saved
   - Monday schedule displays in table
   - Employee available for bookings on Mondays 9am-5pm

### Test: Set Full Week Schedule
1. Add availability for each workday:
   - Monday: 09:00 - 17:00
   - Tuesday: 09:00 - 17:00
   - Wednesday: 09:00 - 17:00
   - Thursday: 09:00 - 17:00
   - Friday: 09:00 - 17:00
   - Saturday: 10:00 - 14:00
2. **Expected Result:** Complete weekly schedule displayed

### Test: Edit Availability
1. Click **Edit** button on an existing availability entry
2. Change end time from 17:00 to 18:00
3. Click **Update Availability**
4. **Expected Result:**
   - Schedule updated
   - New time slots available for booking

### Test: Delete Availability
1. Click **Delete** button on an availability entry
2. Confirm deletion
3. **Expected Result:**
   - Availability removed
   - Employee not available for bookings on that day
   - Warning if there are existing bookings

### Test: Copy Schedule to Another Employee
1. Select an employee with complete schedule
2. Click **Copy Schedule** button
3. Select target employee from dropdown
4. Click **Copy**
5. **Expected Result:**
   - Schedule copied to target employee
   - Both employees now have same availability

### Test: View Time-Off Requests
1. Navigate to **Time-Off Requests** tab
2. **Expected Result:** Table displays all time-off requests with:
   - Employee name
   - Start date
   - End date
   - Reason
   - Status (Pending, Approved, Rejected)
   - Actions (Approve, Reject)

### Test: Approve Time-Off Request
1. Click **Approve** button on a pending request
2. **Expected Result:**
   - Status changes to "Approved"
   - Employee unavailable for bookings during time-off period
   - Approval email sent to employee
   - Dates blocked in calendar

### Test: Reject Time-Off Request
1. Click **Reject** button on a pending request
2. Enter rejection reason (optional)
3. Click **Confirm**
4. **Expected Result:**
   - Status changes to "Rejected"
   - Rejection email sent to employee
   - Employee remains available for bookings

---

## Holidays Management

### Test: View Holidays
1. Navigate to **RoloFlow → Holidays**
2. **Expected Result:** Table displays all holidays with:
   - Holiday name
   - Date
   - Recurring status
   - Description
   - Actions (Edit, Delete)

### Test: Create One-Time Holiday
1. Click **Add Holiday** button
2. Fill in details:
   - **Name:** "Staff Training Day"
   - **Date:** (select future date)
   - **Recurring:** No (unchecked)
   - **Description:** "All staff training - no appointments"
3. Click **Save Holiday**
4. **Expected Result:**
   - Holiday created
   - Date unavailable in booking calendar
   - No bookings can be made on this date

### Test: Create Recurring Holiday
1. Click **Add Holiday** button
2. Fill in details:
   - **Name:** "New Year's Day"
   - **Date:** January 1, 2025
   - **Recurring:** Yes (checked)
   - **Description:** "Annual holiday"
3. Click **Save Holiday**
4. **Expected Result:**
   - Holiday created
   - Recurs every January 1st
   - All future January 1st dates blocked

### Test: Edit Holiday
1. Click **Edit** button on a holiday
2. Change the description
3. Click **Update Holiday**
4. **Expected Result:** Holiday updated successfully

### Test: Delete Holiday
1. Click **Delete** button on a holiday
2. Confirm deletion
3. **Expected Result:**
   - Holiday removed
   - Date becomes available for bookings again

### Test: Holiday Conflict Check
1. Try to create a manual booking on a holiday date
2. **Expected Result:** Date not selectable in calendar or error message displays

---

## Add-ons Management

### Test: View Add-ons
1. Navigate to **RoloFlow → Add-ons**
2. **Expected Result:** Table displays all add-ons with:
   - Add-on name
   - Description
   - Price
   - Duration
   - Status
   - Actions (Edit, Deactivate, Delete)

### Test: Create Add-on
1. Click **Add New Add-on** button
2. Fill in details:
   - **Name:** "Scalp Massage"
   - **Description:** "Relaxing scalp massage treatment"
   - **Price:** 15.00
   - **Duration:** 10 (minutes)
   - **Status:** Active
3. Click **Save Add-on**
4. **Expected Result:**
   - Add-on created
   - Available in booking form
   - Price and duration added to booking total

### Test: Edit Add-on
1. Click **Edit** button on an add-on
2. Change price from 15.00 to 20.00
3. Click **Update Add-on**
4. **Expected Result:**
   - Add-on updated
   - New price reflected in booking form
   - Existing bookings retain original price

### Test: Deactivate Add-on
1. Click **Deactivate** button on an add-on
2. **Expected Result:**
   - Add-on marked as inactive
   - No longer appears in booking form
   - Existing bookings with this add-on unchanged

### Test: Delete Add-on
1. Click **Delete** button on an inactive add-on
2. Confirm deletion
3. **Expected Result:**
   - Add-on deleted from system
   - Cannot delete if add-on is in active bookings

---

## Packages Management

### Test: View Packages
1. Navigate to **RoloFlow → Packages**
2. **Expected Result:** Table displays all packages with:
   - Package name
   - Description
   - Included services
   - Price
   - Savings amount
   - Status
   - Actions (View, Edit, Delete)

### Test: Create Package
1. Click **Add New Package** button
2. Fill in details:
   - **Name:** "Deluxe Spa Package"
   - **Description:** "Complete spa experience"
   - **Services:** Select multiple:
     - ☑ Haircut
     - ☑ Hair Styling
     - ☑ Hair Coloring
   - **Add-ons:** (optional) Select included add-ons
   - **Price:** 150.00
   - **Status:** Active
3. Click **Save Package**
4. **Expected Result:**
   - Package created
   - System calculates regular price vs package price
   - Savings amount displayed
   - Package available in booking form

### Test: View Package Details
1. Click **View** button on a package
2. **Expected Result:** Modal displays:
   - Package name and description
   - List of included services with individual prices
   - List of included add-ons
   - Total duration (sum of all services)
   - Regular price (sum of individual prices)
   - Package price
   - Savings amount
   - Assigned employees

### Test: Edit Package
1. Click **Edit** button on a package
2. Add another service to the package
3. Adjust package price
4. Click **Update Package**
5. **Expected Result:**
   - Package updated
   - New service included
   - Price adjusted
   - Savings recalculated

### Test: Assign Employees to Package
1. Click **Assign Employees** button on a package
2. **Expected Result:** List shows only employees who can perform ALL services in the package
3. Select employees:
   - ☑ John Smith
   - ☑ Jane Stylist
4. Click **Save Assignments**
5. **Expected Result:**
   - Employees assigned to package
   - Only these employees available when booking this package

### Test: Delete Package
1. Click **Delete** button on a package
2. Confirm deletion
3. **Expected Result:**
   - Package deleted
   - Cannot delete if package has active bookings

---

## Reports Access

### Test: View Reports Dashboard
1. Navigate to **RoloFlow → Reports**
2. **Expected Result:** Reports page displays with sections:
   - Revenue Report
   - Bookings Report
   - Employee Performance Report
   - Service Popularity Report

### Test: Generate Revenue Report
1. Select **Revenue Report** tab
2. Choose date range:
   - **Start Date:** First day of current month
   - **End Date:** Today
3. Click **Generate Report**
4. **Expected Result:** Report displays:
   - Total revenue for period
   - Revenue by payment method
   - Revenue by service
   - Revenue by employee
   - Revenue trend chart
   - Average booking value

### Test: Generate Bookings Report
1. Select **Bookings Report** tab
2. Choose date range
3. Click **Generate Report**
4. **Expected Result:** Report displays:
   - Total bookings
   - Bookings by status (confirmed, cancelled, completed, no-show)
   - Bookings by service
   - Bookings by employee
   - Booking trend chart
   - Conversion rate

### Test: Generate Employee Performance Report
1. Select **Employee Performance Report** tab
2. Choose date range
3. Select employee or "All Employees"
4. Click **Generate Report**
5. **Expected Result:** Report displays:
   - Total bookings per employee
   - Revenue generated per employee
   - Average rating (if ratings enabled)
   - Cancellation rate per employee
   - Utilization rate (booked hours vs available hours)

### Test: Generate Service Popularity Report
1. Select **Service Popularity Report** tab
2. Choose date range
3. Click **Generate Report**
4. **Expected Result:** Report displays:
   - Most booked services
   - Least booked services
   - Revenue by service
   - Service booking trend
   - Add-ons popularity

### Test: Export Report
1. Generate any report
2. Click **Export to CSV** button
3. **Expected Result:**
   - CSV file downloads
   - Contains all report data
   - Properly formatted for Excel/Sheets

### Test: Print Report
1. Generate any report
2. Click **Print Report** button
3. **Expected Result:**
   - Print-friendly version opens
   - Report formatted for printing
   - Charts and tables included

---

## Frontend Booking Form Testing

### Test: Add Booking Form to Page
1. Navigate to **Pages** in WordPress
2. Create or edit a page
3. Add shortcode:
   ```
   [roloflow_booking]
   ```
4. Publish page
5. View page on frontend
6. **Expected Result:** Booking form displays correctly

### Test: Complete Customer Booking (Manager Testing Frontend)
1. Open booking form on frontend
2. Complete full booking flow:
   - Select service
   - Select employee
   - Select add-ons
   - Select date and time
   - Enter customer details
   - Accept terms
   - Complete payment
3. **Expected Result:**
   - Booking created successfully
   - Appears in admin bookings list
   - Confirmation email sent

### Test: Verify Availability Accuracy
1. As manager, create a manual booking for specific date/time
2. Open frontend booking form
3. Select same service and employee
4. Navigate to date/time selection
5. **Expected Result:**
   - Booked time slot not available
   - Other time slots still available
   - Calendar reflects accurate availability

### Test: Verify Holiday Blocking
1. As manager, create a holiday for tomorrow
2. Open frontend booking form
3. Try to select tomorrow's date
4. **Expected Result:**
   - Tomorrow's date is disabled/grayed out
   - Cannot select holiday dates

### Test: Verify 24-Hour Restriction
1. Open frontend booking form
2. Try to book for today or tomorrow (within 24 hours)
3. **Expected Result:**
   - Dates within 24 hours are disabled
   - Time slots within 24 hours are filtered out
   - Can only book 24+ hours in advance

### Test: Verify Service Pricing
1. As manager, edit a service price
2. Open frontend booking form
3. Select that service
4. **Expected Result:**
   - Updated price displays correctly
   - Add-ons prices are accurate
   - Total calculation is correct

### Test: Verify Employee Assignments
1. As manager, remove a service from an employee
2. Open frontend booking form
3. Select that service
4. **Expected Result:**
   - Employee no longer appears in employee selection
   - Only employees assigned to service are shown

---

## Manager Limitations

### Test: Cannot Access Settings
1. Try to navigate to **RoloFlow → Settings** (should not be in menu)
2. Try direct URL access: `/wp-admin/admin.php?page=roloflow-settings`
3. **Expected Result:**
   - Menu item not visible
   - Direct access denied or redirected
   - Error message: "You do not have permission to access this page"

### Test: Cannot Edit Email Templates
1. Try to navigate to **RoloFlow → Email Templates** (should not be in menu)
2. Try direct URL access: `/wp-admin/admin.php?page=roloflow-email-templates`
3. **Expected Result:**
   - Menu item not visible
   - Direct access denied

### Test: Cannot Manage Custom Fields
1. Try to navigate to **RoloFlow → Custom Fields** (should not be in menu)
2. Try direct URL access: `/wp-admin/admin.php?page=roloflow-custom-fields`
3. **Expected Result:**
   - Menu item not visible
   - Direct access denied

### Test: Cannot Create Employee Accounts
1. Navigate to **RoloFlow → Employees**
2. **Expected Result:**
   - No "Add New Employee" button visible
   - Can only assign services to existing employees
   - Cannot create new WordPress user accounts

---

## Manager Testing Checklist

### Dashboard
- [ ] View dashboard statistics
- [ ] View today's appointments
- [ ] Quick create booking

### Bookings
- [ ] View all bookings
- [ ] Filter by status
- [ ] Filter by date range
- [ ] Search bookings
- [ ] View booking details
- [ ] Cancel booking
- [ ] Reschedule booking
- [ ] Create manual booking
- [ ] Mark as completed
- [ ] Mark as no show

### Services
- [ ] View all services
- [ ] Create new service
- [ ] Edit service
- [ ] Deactivate service
- [ ] Delete service
- [ ] Validate service fields

### Employees
- [ ] View all employees
- [ ] Assign services to employee
- [ ] Remove services from employee
- [ ] View employee schedule
- [ ] View employee bookings

### Schedule
- [ ] Set employee availability
- [ ] Set full week schedule
- [ ] Edit availability
- [ ] Delete availability
- [ ] Copy schedule to another employee
- [ ] View time-off requests
- [ ] Approve time-off request
- [ ] Reject time-off request

### Holidays
- [ ] View holidays
- [ ] Create one-time holiday
- [ ] Create recurring holiday
- [ ] Edit holiday
- [ ] Delete holiday
- [ ] Verify holiday blocks bookings

### Add-ons
- [ ] View add-ons
- [ ] Create add-on
- [ ] Edit add-on
- [ ] Deactivate add-on
- [ ] Delete add-on

### Packages
- [ ] View packages
- [ ] Create package
- [ ] View package details
- [ ] Edit package
- [ ] Assign employees to package
- [ ] Delete package

### Reports
- [ ] Generate revenue report
- [ ] Generate bookings report
- [ ] Generate employee performance report
- [ ] Generate service popularity report
- [ ] Export report to CSV
- [ ] Print report

### Frontend Testing
- [ ] Add booking form to page
- [ ] Complete customer booking
- [ ] Verify availability accuracy
- [ ] Verify holiday blocking
- [ ] Verify 24-hour restriction
- [ ] Verify service pricing
- [ ] Verify employee assignments

### Limitations Testing
- [ ] Cannot access settings
- [ ] Cannot edit email templates
- [ ] Cannot manage custom fields
- [ ] Cannot create employee accounts

---

## Common Manager Tasks

### Daily Tasks
1. Check dashboard for today's appointments
2. Review and confirm pending bookings
3. Handle customer booking requests
4. Respond to time-off requests

### Weekly Tasks
1. Review upcoming week's schedule
2. Generate weekly revenue report
3. Check employee utilization
4. Update service availability if needed

### Monthly Tasks
1. Generate monthly reports
2. Review service popularity
3. Analyze employee performance
4. Plan for upcoming holidays

---

**Manager Testing Complete!** All manager-level features have been thoroughly tested.
